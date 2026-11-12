# ShopSphere GitOps

This repository is the only thing Argo CD deploys. Service repositories build images. This repository decides which image tag runs in each environment.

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
