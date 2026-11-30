# todo-app-fastapi-config

[getting-started-todo-app-fastapi-claude](https://github.com/cstpeace0191/getting-started-todo-app-fastapi-claude) 의 **Config 저장소**입니다 (보충자료 Lab 4).
클러스터가 따라야 할 상태(Kubernetes 매니페스트)만 담고, 앱 소스 코드는 담지 않습니다.
Argo CD 가 이 저장소를 Pull 해서 클러스터에 동기화합니다.

```
todo-app-fastapi-config/
├── base/                        # 공통 Deployment(todo-app :3000) · Service(ClusterIP :80 → 3000)
├── overlays/
│   ├── dev/kustomization.yaml   # todo-dev  · 자동 Sync
│   ├── stg/kustomization.yaml   # todo-stg  · 자동 Sync
│   └── prod/kustomization.yaml  # todo-prod · LoadBalancer · 메모리 512Mi · 수동 Sync
├── argocd/
│   ├── project.yaml             # AppProject todo — 허용 저장소 · todo-* 네임스페이스 · prod Sync Window
│   ├── applicationset.yaml      # todo-dev · todo-stg · todo-prod 생성 (prod 는 automated 없음)
│   └── root-app.yaml            # (선택) App of Apps
└── .github/workflows/validate.yml   # PR 마다 kustomize build → kubeconform · kube-linter
```

| 단계 | 누가 | 무엇을 |
|---|---|---|
| dev | App 저장소 `build-and-promote.yml` (main CI 성공 후 자동) | 새 이미지 `ghcr.io/cstpeace0191/todo-app-fastapi:<SHA>` → `overlays/dev` newTag PR |
| stg · prod | 사람이 수동 실행 (`target_env`, `image_tag`) | 검증된 SHA 로 `overlays/stg` · `overlays/prod` PR |
| 반영 | Argo CD | dev · stg 는 자동 Sync, prod 는 `argocd app sync todo-prod` |
| 롤백 | 사람 | 승격 PR 의 머지 커밋을 `git revert` |

초기 `newTag: main` 은 `build-and-promote.yml` 이 SHA 태그와 함께 붙이는 가변 태그입니다. 첫 승격 PR 부터 커밋 SHA 로 바뀝니다.
`images[].name` 에는 태그를 붙이지 않습니다 — `build-and-promote.yml` 의 yq 가 이 이름과 같은 항목만 고칩니다.
