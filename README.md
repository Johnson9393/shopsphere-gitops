# ShopSphere GitOps


![Traffic from DNS to the pod](docs/traffic.svg)

![Infrastructure availability, scale, and failure](docs/platform.svg)

![DevSecOps pipeline](docs/pipeline.svg)



This repository is the only thing Argo CD deploys.

```mermaid
flowchart LR
  pr[Pull request checks] --> main[Merge to main]
  main --> ecr[Signed image in dev ECR]
  ecr --> dev[values/dev.yaml]
  dev --> argo[Argo CD]
  argo --> pods[Pods]
  qa[QA UAT pre-prod prod pull request] --> argo
```

Traffic in the cluster still starts at Route 53 and CloudFront, then the ALB, the Ingress, and `api-gateway`, then the service pod. The full diagram is in the platform README. Docs mask account numbers: non-prod ends in `7726`, prod ends in `6823`, management ends in `5105`.

Service repositories build images. This repository decides which image tag runs in each environment.

## Layout

```text
shopsphere-gitops/
├── <service>/values/
│   ├── dev.yaml
│   ├── qa.yaml
│   ├── uat.yaml
│   ├── preprod.yaml
│   └── prod.yaml
└── apps/
    ├── dev/
    ├── qa/
    ├── uat/
    ├── preprod/
    └── prod/
```

Each file under `apps/<env>/` is one Argo CD Application. It has two sources:

- the Helm chart in `shopsphere-<service>` at `helm/<service>`
- the value file in this repository, `<service>/values/<env>.yaml`

Dev, QA, and UAT image names point at the non-prod registry. Pre-prod and prod image names point at the prod-account registry.

## What syncs by itself

| Environment | Sync |
|---|---|
| dev, qa, uat, preprod | Argo CD syncs when Git changes |
| prod | Sync is manual |

## How a tag moves

1. The service pipeline updates only `values/dev.yaml`.
2. QA and UAT change when a pull request edits that service's value file. `@Johnson9393/qa-team` is the code owner.
3. Pre-prod and prod change the same way. `@Johnson9393/release-team` is the code owner.
4. After the prod pull request merges, open Argo CD at `https://argocd.prod.infralabx.space` and press Sync.

The platform that Argo CD runs on is [shopsphere-infra](https://github.com/Johnson9393/shopsphere-infra).

Images and the private image buckets are copied to `us-west-1` as well as to the other account. Every environment creates the database password, the queue password, and the JWT with a Lambda. Terraform stores the secret name. External Secrets mounts the value. Redis uses IAM authentication, so no Redis password is stored. The Lambda rotates those passwords every 7 days. The application stores image URLs. It does not upload files, so there is no virus scan.
