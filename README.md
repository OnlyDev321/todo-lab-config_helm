# todo-lab-config_helm

Helm-based Argo CD configuration for the `OnlyDev321/todo-lab` application.

- The app workflow publishes `asia-northeast3-docker.pkg.dev/cs-project-m8ta35ob/todo-lab/todo-lab:<commit-sha>`.
- `envs/dev/values.yaml`, `envs/stg/values.yaml`, and `envs/prod/values.yaml` hold environment image tags.
- Argo CD creates `todo-helm-dev`, `todo-helm-stg`, and `todo-helm-prod` from `argocd/applicationset.yaml`.
- A promotion PR changes the selected environment’s `image.tag`; dev syncs automatically, while stg and prod require manual sync.

See [todo-lab-config_helm.md](todo-lab-config_helm.md) for the full lab configuration notes.
