# Argo CD on EKS via Terraform

Terraform puts Argo CD into an existing EKS cluster as a Helm release, and after
that Argo CD deploys everything else out of a separate git repository. Once the
bootstrap is done I never apply anything by hand.

GitOps repository: **https://github.com/Zadorozhnyi/goit-argo**

```
terraform/argocd/
├── main.tf         namespace, helm_release, ApplicationSet
├── provider.tf     EKS lookup + aws / kubernetes / helm providers
├── terraform.tf    required_version and provider versions
├── variables.tf    cluster name, namespace, chart version, repo URL
├── outputs.tf      ready-made port-forward and password commands
├── backend.tf      S3 state
└── values/argocd-values.yaml
```

## Prerequisites

A running EKS cluster. I reused the one from the previous assignment
(`mlops-eks` in us-east-1, built by
[goit-mlops-hw-05](https://github.com/Zadorozhnyi/goit-mlops-hw-05)); apply
`vpc/` then `eks/` there first. Also Terraform 1.10+, AWS CLI v2, kubectl and
Helm.

The cluster name is a variable, so pointing this at another cluster is one
`-var` away.

## Running it

```bash
cd terraform/argocd
terraform init
```

**First run on a fresh cluster needs two applies:**

```bash
terraform apply -target=helm_release.argocd
terraform apply
```

The reason is annoying and I could not find a way around it. `kubernetes_manifest` validates the
ApplicationSet CRD while planning, and that CRD only appears once the Helm
chart is installed. `depends_on` does not help, because the check happens
before apply gets anywhere. So the first apply installs Argo CD and its CRDs,
and the second creates the ApplicationSet. Every later apply is a plain
`terraform apply`.

## Check that Argo CD is up

```bash
kubectl get pods -n infra-tools
```

Five `argocd-` pods: server, repo-server, application controller,
applicationset controller and redis. All of them should reach Running.

## Argo CD UI

```bash
kubectl port-forward svc/argocd-server -n infra-tools 8080:80
```

Then http://localhost:8080. Username `admin`, password from the secret the
chart generates:

```bash
kubectl -n infra-tools get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d
```

The service is ClusterIP and the server runs with `--insecure`, so the UI is
plain http over the forwarded port and there is no LoadBalancer bill and no
certificate warning. `terraform output` prints both commands if you would
rather copy them.

## Check the ApplicationSet did its job

```bash
kubectl get applicationset -n infra-tools
kubectl get applications -n infra-tools
```

The ApplicationSet scans `namespace/*` in the GitOps repo and creates one
Application per directory, named after it: `ns-application` and
`ns-infra-tools`. Both should be Synced and Healthy.

## Check the demo app

```bash
kubectl get deploy -n application
kubectl get pods -n application
```

Three `demo-nginx` pods. I never applied that manifest anywhere: Argo CD read
it from git and built the namespace, the Deployment and the Service on its own.
It started at two replicas, and the third arrived through a push, which is the
whole point of the exercise.

```bash
kubectl -n application port-forward deployment/demo-nginx 8081:80
```

http://localhost:8081 shows the nginx welcome page.

To watch GitOps actually work, change `replicas` in
`namespace/application/demo-nginx.yaml`, push, and wait up to a minute. Mine
took 32 seconds from push to a new pod running.

## The one thing that bit me

The reconciliation interval is 60s instead of the 180s default so this demo
does not need a three minute pause. I first put it in the wrong place:

```yaml
configs:
  params:
    timeout.reconciliation: 60s   # wrong, silently ignored
```

`configs.params` renders into the `argocd-cmd-params-cm` ConfigMap, which holds
startup flags for the components. `timeout.reconciliation` is read from
`argocd-cm`, which is what `configs.cm` renders. Nothing complains: the value
sits in a ConfigMap nobody reads, and polling quietly stays at 180s.

I only noticed because I pushed a change and watched the cluster ignore it for
three minutes. Worth checking after any values edit:

```bash
kubectl get cm argocd-cm -n infra-tools -o jsonpath='{.data.timeout\.reconciliation}'
```

## A couple of choices I made

`infra-tools` is created by Terraform, and the GitOps repo also describes it in
`namespace/infra-tools/ns.yaml` because the task asks for that file. Two owners
for one object needs care, so I did two things. The manifest carries
`argocd.argoproj.io/sync-options: Prune=false,Delete=false`, otherwise a prune
could delete the namespace Argo CD is running in and take the controller down
with it. And the Terraform resource ignores label changes, otherwise every plan
shows a diff over the tracking labels Argo CD stamps on the namespace.

All chart settings live in `values/argocd-values.yaml`: ClusterIP service,
`--insecure`, RBAC defaulting to read-only, the reconciliation timeouts, and
`applicationSet.enabled`. Nothing about Argo CD's behaviour is buried in
`main.tf`.

I kept the resource requests small. The cluster runs t3.small nodes, because
this AWS account is capped at Free Tier instance types.

## Cleaning up

```bash
terraform destroy
```

That removes Argo CD, the ApplicationSet and the namespace. Anything Argo CD
created from git (the `application` namespace and the demo deployment) goes
with it, since deleting the ApplicationSet cascades to its Applications. Then
destroy `eks/` and `vpc/` in the other repo, in that order.

The S3 state bucket is not managed by Terraform and stays.
