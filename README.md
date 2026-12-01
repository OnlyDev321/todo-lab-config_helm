# todo-lab-config_helm

[getting-started-todo-app-fastapi](https://github.com/cstpeace0191/getting-started-todo-app-fastapi) 의 **helm 기반 Config 저장소**입니다 (보충자료 Lab 4).
클러스터가 따라야 할 상태(Kubernetes 매니페스트)만 담고, 앱 소스 코드는 담지 않습니다.
Argo CD 가 이 저장소를 Pull 해서 클러스터에 동기화합니다.

```
todo-lab-config_helm/
├── charts/todo-app/             # Helm 차트 — 세 환경 공통 Deployment(todo-app :3000) · Service(ClusterIP :80 → 3000)
│   ├── Chart.yaml
│   ├── values.yaml              # 공통 기본값 (Kustomize 의 base/ 에 해당)
│   └── templates/               # _helpers.tpl · deployment.yaml · service.yaml
├── envs/
│   ├── dev/values.yaml          # todo-dev  · 자동 Sync
│   ├── stg/values.yaml          # todo-stg  · 자동 Sync
│   └── prod/values.yaml         # todo-prod · LoadBalancer · 메모리 512Mi · 수동 Sync
├── argocd/
│   ├── project.yaml             # AppProject todo — 허용 저장소 · todo-* 네임스페이스 · prod Sync Window
│   ├── applicationset.yaml      # todo-dev · todo-stg · todo-prod 생성 (차트 + envs/<env>/values.yaml, prod 는 automated 없음)
│   ├── root-app.yaml            # (선택) App of Apps
│   └── notifications-cm.yaml    # (선택) Sync 실패 → GitHub repository_dispatch
└── .github/workflows/validate.yml   # PR 마다 helm lint · helm template → kubeconform · kube-linter
```

| 단계 | 누가 | 무엇을 |
|---|---|---|
| dev | App 저장소 `ci-build-promote-publish.yml` (main push → 검사 · 빌드 · publish 성공 후 자동) | 새 이미지 `ghcr.io/cstpeace0191/todo-lab:<SHA>` → `envs/dev/values.yaml` `image.tag` PR |
| stg · prod | 사람이 수동 실행 (`target_env`, `image_tag`) | 검증된 SHA 로 `envs/stg` · `envs/prod` 의 `image.tag` PR |
| 반영 | Argo CD | dev · stg 는 자동 Sync, prod 는 `argocd app sync todo-prod` |
| 롤백 | 사람 | 승격 PR 의 머지 커밋을 `git revert` |

`image.tag` 는 항상 **커밋 SHA** 입니다. 비어 있거나 `latest` 면 차트가 렌더링 단계에서 실패합니다 (`_helpers.tpl` 의 `required` · `fail`).
`image.repository` 에는 태그를 붙이지 않습니다 — promote job 의 `env.IMAGE` 와 같아야 합니다.

> **Kustomize → Helm 전환 메모** — 리소스 이름(`todo-app`)과 Deployment selector(`app.kubernetes.io/name: todo-app`)를 그대로 유지했으므로,
> 이미 떠 있는 `todo-dev/stg/prod` 는 ApplicationSet 을 바꿔 적용해도 **삭제 · 재생성 없이** 이어받습니다 (라벨 2개 추가로 한 번 OutOfSync → Sync).
> App 저장소의 promote job 은 4절대로 `envs/<env>/values.yaml` 을 고치도록 바꿔야 합니다.

---

## 1. 왜 이렇게 구성했나

### 1-1. App 저장소와 Config 저장소를 나눈 이유

| 저장소 | 담는 것 | 바뀌는 계기 | 쓰기 권한 |
|---|---|---|---|
| App `cstpeace0191/todo-lab9` (Public) | 소스 코드 · Dockerfile · CI 워크플로 | 개발자의 코드 변경 | 개발자 |
| Config `cstpeace0191/todo-lab-config` (Private) | **어느 환경에 어떤 이미지를 어떻게 띄울지** (매니페스트) | 승격 PR 머지 | CI 봇(PAT) · 승인자 |

- **Git 이 배포의 단일 기준(Single Source of Truth)** 입니다. 클러스터에 무엇이 떠 있어야 하는지는 이 저장소 main 만 보면 압니다.
- **CI 는 클러스터에 접근하지 않습니다.** GitHub Actions 에 kubeconfig · 클러스터 자격 증명을 줄 필요가 없고, Argo CD 가 클러스터 **안에서** Git 을 Pull 합니다 (Pull 방식 GitOps).
- 코드 커밋과 배포 이력이 분리됩니다. `git log` 가 곧 "언제 · 어느 환경에 · 어떤 SHA 를 배포했는가" 의 감사 기록이고, 롤백은 `git revert` 한 번입니다.
- 매니페스트만 바뀌는 변경(메모리 · replica 등)에 앱 CI 를 다시 돌리지 않습니다.
- Private 이므로 Argo CD 에는 **읽기 전용 PAT**, CI 에는 **쓰기 PAT(`CONFIG_REPO_TOKEN`)** 를 따로 줍니다 (최소 권한).

### 1-2. Helm 차트 + 환경별 values

- **`charts/todo-app/`** — 세 환경 공통의 Deployment · Service 템플릿과 기본값(`values.yaml`). 환경별 차이는 여기 넣지 않습니다.
  - `replicaCount: 1` · `strategy: Recreate` — DB 가 SQLite 파일이라 파드 2개가 동시에 쓰면 안 됨
  - `emptyDir` 볼륨 `/data` · `/tmp` — `readOnlyRootFilesystem: true` 에서 쓰기 가능한 경로만 열어 둠 (학습용: 파드가 바뀌면 데이터 초기화)
  - non-root(10001) · `capabilities: drop ALL` · `seccompProfile: RuntimeDefault` — 보안 기본값 (`podSecurityContext` · `securityContext`)
  - readiness · liveness probe `/api/greeting` — Argo CD 의 **Healthy** 판정 근거
  - `env.AI_CLASSIFY_ENABLED: "false"` — Anthropic API 키 Secret 없이도 동작
  - `fullnameOverride: todo-app` — Release 이름과 무관하게 리소스 이름을 `todo-app` 으로 고정
- **`envs/<env>/values.yaml`** — 환경별 차이만 적습니다. Helm 은 `-f` 로 준 파일을 차트 `values.yaml` 위에 **깊은 병합(deep merge)** 합니다.

| values | 네임스페이스 | 차이 |
|---|---|---|
| `envs/dev` | `todo-dev` | `image.tag` 만 |
| `envs/stg` | `todo-stg` | `image.tag` 만 (dev 와 같은 구성 → "운영 직전 검증") |
| `envs/prod` | `todo-prod` | `image.tag` + `service.type: LoadBalancer`(외부 IP) + `resources.limits.memory: 512Mi` |

- 환경 라벨 `app.kubernetes.io/environment` 는 메타데이터에만 붙입니다. Deployment `selector` 는 생성 후 바꿀 수 없으므로(immutable) `selectorLabels` 에는 `app.kubernetes.io/name` 하나만 둡니다.
- 네임스페이스는 values 에 적지 않습니다. 템플릿은 `{{ .Release.Namespace }}` 를 쓰고, Argo CD 가 destination 네임스페이스(`todo-<env>`)를 넘겨줍니다.
- **이미지 태그는 `image.tag` 한 줄로만** 바꿉니다. 승격 PR 의 diff 가 항상 한 줄이라 리뷰가 쉽고, 기계(yq)가 안전하게 고칠 수 있습니다.
- `image.tag` 는 `main` 같은 가변 태그가 아니라 **커밋 SHA** 입니다. 같은 태그는 항상 같은 이미지이므로 "dev 에서 검증한 바로 그 이미지" 가 stg · prod 로 올라갑니다 (재빌드 없음).

로컬에서 렌더링 결과 확인:

```bash
helm lint charts/todo-app -f envs/prod/values.yaml --strict
helm template todo-app charts/todo-app -n todo-prod -f envs/prod/values.yaml
```

> Argo CD 는 Helm 차트를 `helm template` 으로 렌더링한 뒤 `kubectl apply` 하듯 적용합니다. 클러스터에 Helm release(Secret)가 생기지 않으므로 `helm list` · `helm rollback` 은 쓰지 않고, 이력 · 롤백은 Git 으로 합니다.

### 1-3. `argocd/` — Argo CD 가 읽는 설정

**`project.yaml` — AppProject `todo` (울타리)**

| 설정 | 값 | 이유 |
|---|---|---|
| `sourceRepos` | 이 저장소만 | 다른 저장소의 매니페스트가 섞여 배포되는 것을 막음 |
| `destinations` | 같은 클러스터의 `todo-*` 네임스페이스만 | `kube-system` · `argocd` 등을 건드리지 못하게 |
| `clusterResourceWhitelist` | Namespace 만 | `CreateNamespace=true` 에 필요한 최소한 |
| `namespaceResourceWhitelist` | Deployment · Service 만 | 그 외(Secret · Ingress 등)가 들어오면 Sync 거부 → 필요하면 여기에 추가 |
| `syncWindows` | `todo-prod` 는 평일 10:00 KST 부터 8시간만 허용, `manualSync: true` | 운영 배포 시간 통제. 창 밖이어도 사람의 수동 Sync 는 허용 |

**`applicationset.yaml` — ApplicationSet `todo` (Application 3개를 찍어내는 틀)**

- `list` generator 의 `env: dev · stg · prod` 마다 Application `todo-{{.env}}` 를 만듭니다.
  - source: 이 저장소 `main` 의 Helm 차트 `charts/todo-app` + `helm.valueFiles: ../../envs/{{.env}}/values.yaml`
  - `helm.releaseName: todo-app` — 기본값(Application 이름 `todo-dev` 등) 대신 고정
  - destination: 네임스페이스 `todo-{{.env}}`
- 세 Application 을 따로 쓰면 오타 · 설정 차이가 생기기 쉬워, 하나의 템플릿으로 통일했습니다. 환경을 추가할 때는 `elements` 에 한 줄 + `envs/<env>/values.yaml` 하나면 됩니다.
- `templatePatch` 로 **`auto: true` 인 dev · stg 에만** `automated` (prune · selfHeal) 를 붙입니다.
  - `prune` — Git 에서 지운 리소스를 클러스터에서도 삭제
  - `selfHeal` — 누가 `kubectl edit` 로 바꿔도 Git 상태로 되돌림 (drift 방지)
  - prod 는 automated 가 없어 머지돼도 **OutOfSync 로 대기** → 사람이 Sync (승인 단계)
- `CreateNamespace=true` — 네임스페이스를 미리 만들 필요 없음
- `retry` 2회 — 계속 실패하면 phase `Failed` → `notifications-cm.yaml` 의 알림 트리거

**`root-app.yaml` — App of Apps (선택)**

- `argocd/` 폴더 자체를 Application `todo-root` 로 등록합니다. 이후 `project.yaml` · `applicationset.yaml` 수정도 **PR 머지만으로** 반영됩니다 (`kubectl apply` 불필요).
- `project: default` 를 씁니다 — `todo` 프로젝트를 만드는 앱이 `todo` 프로젝트 안에 있을 수 없기 때문입니다. `prune: false` 로 실수로 파일을 지워도 ApplicationSet 이 통째로 사라지지 않게 했습니다.

**`notifications-cm.yaml` (선택)** — Sync 실패 시 GitHub `repository_dispatch` (`argocd-sync-failed`) 이벤트를 보냅니다. `argocd-notifications-secret` 에 `github-token` 을 넣어야 동작합니다.

### 1-4. `.github/workflows/validate.yml` — PR 검증

승격 PR · 수동 수정 PR 마다 dev · stg · prod 3개 환경을 각각:

1. `helm lint --strict` — 차트 · values 문법 검사
2. `helm template` — 차트 + `envs/<env>/values.yaml` 이 렌더링되는지 (`image.tag` 누락 · `latest` 면 여기서 실패)
3. `kubeconform -strict` — Kubernetes 1.33 스키마에 맞는지
4. `kube-linter` (`.kube-linter.yaml`) — non-root · readOnly 루트 FS · 권한 상승 금지 · CPU/메모리 requests · probe · `latest` 태그 금지 · Service 대상 존재 여부

잘못된 매니페스트가 main 에 들어가 Argo CD Sync 가 실패하는 일을 **머지 전에** 막습니다.

---

## 2. Argo CD 에 이 저장소 등록하기

대상 클러스터: GKE `gke_ssu-agent-vertex-12345_asia-northeast3-a_suntaechung-k8s-cluster` (Argo CD v3.6.1, 네임스페이스 `argocd`).
설치는 App 저장소의 `GKE-workflow.md` 6절, 자세한 진행 기록은 `ArgoCD-workflow.md` 참고.

### 2-1. Argo CD 로그인

```bash
kubectl config use-context gke_ssu-agent-vertex-12345_asia-northeast3-a_suntaechung-k8s-cluster
kubectl port-forward svc/argocd-server -n argocd 8080:443        # 별도 터미널에서 계속 실행
argocd admin initial-password -n argocd
argocd login localhost:8080 --username admin --insecure
```

> kind 와 GKE 의 Argo CD 를 같은 `localhost:8080` 으로 번갈아 쓰면 CLI 세션이 꼬여 `invalid session: token signature is invalid` 가 납니다. 다시 `argocd login` 하거나 포트를 나눕니다 (예: kind 8081).

### 2-2. 읽기 전용 PAT 만들기

이 저장소는 Private 이므로 Argo CD 의 repo-server 가 clone 할 권한이 필요합니다.

1. GitHub → Settings → Developer settings → **Personal access tokens → Fine-grained tokens** → Generate new token
2. Resource owner `cstpeace0191`, 만료 기간 설정
3. Repository access: **Only select repositories** → `todo-lab-config`
4. Permissions → Repository permissions → **Contents: Read-only** (Metadata: Read-only 는 자동)
5. 생성된 `github_pat_…` 값을 복사 (다시 볼 수 없음)

> CI 의 `CONFIG_REPO_TOKEN`(쓰기 권한)을 재사용하지 않습니다. Argo CD 에는 읽기만 필요합니다.

### 2-3. 저장소 등록

**CLI** — `--password` 를 빼면 프롬프트에 PAT 를 붙여 넣습니다 (셸 히스토리에 남지 않음).

```bash
argocd repo add https://github.com/cstpeace0191/todo-lab-config.git --username cstpeace0191
argocd repo list            # CONNECTION STATUS: Successful
```

**웹 UI** — Settings → Repositories → **+ Connect Repo** → VIA HTTPS, Type `git`, Project `default`, URL 위 주소, Username `cstpeace0191`, Password 에 **GitHub 에서 만든 PAT 값** → Connect.

**Secret (선언형)** — 라벨 `argocd.argoproj.io/secret-type=repository` 가 붙은 Secret 을 Argo CD 가 저장소로 인식합니다.

```bash
kubectl -n argocd create secret generic repo-todo-lab-config \
  --from-literal=type=git \
  --from-literal=url=https://github.com/cstpeace0191/todo-lab-config.git \
  --from-literal=username=cstpeace0191 \
  --from-literal=password=<GitHub 에서 만든 PAT 값>
kubectl -n argocd label secret repo-todo-lab-config argocd.argoproj.io/secret-type=repository
```

| 오류 | 원인 |
|---|---|
| `Write access to repository not granted` · `authentication required` | PAT 에 `todo-lab-config` 가 선택되지 않았거나 Contents 권한 없음 → PAT 수정 후 `argocd repo add … --upsert` |
| `invalid session: token signature is invalid` | 다른 Argo CD 인스턴스의 CLI 세션 → `argocd login` 다시 |

### 2-4. AppProject · ApplicationSet 적용

이 저장소를 clone 한 폴더에서:

```bash
kubectl apply -f argocd/project.yaml -f argocd/applicationset.yaml
# 또는 App of Apps 하나만:  kubectl apply -f argocd/root-app.yaml

argocd app list
# todo-dev   Synced  Healthy  Auto-Prune
# todo-stg   Synced  Healthy  Auto-Prune
# todo-prod  OutOfSync Missing Manual       ← prod 는 사람이 Sync 할 때까지 대기
```

`argocd app get todo-dev` · `kubectl get deploy,pods,svc -n todo-dev` 로 이미지 · 상태를 확인합니다.

---

## 3. GitHub Actions 에서 배포까지의 흐름

GitHub Actions 는 **클러스터에 직접 배포하지 않습니다.** 하는 일은 "이미지를 만들고, 이 저장소에 `image.tag` 를 바꾸는 PR 을 여는 것" 까지이고, 실제 배포는 그 PR 이 머지된 뒤 Argo CD 가 합니다.

```
 ① 개발자: todo-lab9 main 에 push
      │
      ▼
 ② todo-lab9 / ci-build-promote-publish.yml
      check-inputs → backend · client 테스트 → docker build + 스모크
        → publish : ghcr.io/cstpeace0191/todo-lab:<SHA> (+ :main)   [GITHUB_TOKEN]
                    GAR …/suntaechung-repo/todo-lab:<SHA>          [WIF, 선택]
        → promote : todo-lab-config 를 checkout                     [CONFIG_REPO_TOKEN]
                    yq 로 envs/dev/values.yaml 의 image.tag = <SHA>
                    브랜치 promote/dev-<SHA7> push → PR "promote(dev): todo-app <SHA7>"
      │
      ▼
 ③ todo-lab-config / validate.yml   (PR 검사: dev · stg · prod 렌더링 · 스키마 · lint)
      │
      ▼
 ④ 사람: PR 리뷰 · 머지  → main 커밋이 바뀜
      │
      ▼
 ⑤ Argo CD (GKE 안)   3분마다 main 을 Pull (또는 Refresh)
      charts/todo-app + envs/dev 렌더링 결과 ≠ 클러스터 상태 → OutOfSync
      todo-dev 는 automated → 자동 Sync → 새 ReplicaSet → 노드가 ghcr 에서 이미지 pull
      readiness probe 통과 → Synced · Healthy
```

### 3-1. dev — main push 마다 자동

| 단계 | 어디서 | 결과 |
|---|---|---|
| 이미지 빌드 · push | App 저장소 publish job | `todo-lab:<SHA>` |
| 승격 PR | promote job (`TARGET_ENV=dev`, `IMAGE_TAG=github.sha`) | `promote/dev-<SHA7>` → PR |
| 검증 | 이 저장소 `validate.yml` | dev · stg · prod pass |
| 배포 | PR 머지 → Argo CD 자동 Sync | `todo-dev` 에 새 이미지 |

같은 SHA 로 다시 실행해도 브랜치만 갱신하고 PR 을 중복으로 만들지 않습니다. `image.tag` 가 이미 그 SHA 면 "이미 <SHA> 입니다" 로 끝납니다.
여러 번 push 해서 dev 승격 PR 이 여러 개 쌓이면 **가장 최신 PR 만 머지**하고 나머지는 닫습니다.

### 3-2. stg · prod — 검증된 SHA 를 수동 승격 (재빌드 없음)

```bash
# stg
gh workflow run ci-build-promote-publish.yml -R cstpeace0191/todo-lab9 --ref main \
  -f target_env=stg -f image_tag=<dev 에서 검증한 SHA>
# → check-inputs · promote 만 실행 (빌드 · publish 는 skipped) → PR "promote(stg)" → 머지 → todo-stg 자동 Sync

# prod
gh workflow run ci-build-promote-publish.yml -R cstpeace0191/todo-lab9 --ref main \
  -f target_env=prod -f image_tag=<같은 SHA>
# → PR "promote(prod)" → 머지 → todo-prod 는 OutOfSync 로 대기
argocd app sync todo-prod      # 사람이 승인 = Sync (평일 10~18시 KST 창, manualSync 허용)
argocd app wait todo-prod --health --timeout 300
```

GUI: todo-lab9 → Actions → **CI · Publish · Promote** → **Run workflow** → `target_env` · `image_tag` 입력.

`image_tag` 는 커밋 SHA 형식(`^[0-9a-f]{7,40}$`)만 허용됩니다. 해당 태그 이미지가 레지스트리에 있어야 하므로 반드시 **dev 에 배포됐던 SHA** 를 씁니다.

### 3-3. 실제 진행 예 (8c4095e)

| 환경 | 승격 PR | 반영 | 확인 |
|---|---|---|---|
| dev | #4 (자동 생성 · #2 · #3 은 닫음) | 자동 Sync | port-forward → `/api/greeting` OK |
| stg | #5 (workflow_dispatch run 46559582712) | 자동 Sync | port-forward → `/api/greeting` OK |
| prod | #6 (workflow_dispatch run 46569594736) | `argocd app sync todo-prod` | `http://34.64.252.42/api/greeting` OK |

세 환경 모두 `ghcr.io/cstpeace0191/todo-lab:8c4095e3f08b7ebb0e39ab75675a0740bc0c0a42` — Synced · Healthy.

> prod 의 LoadBalancer 는 **HTTP(80) 만** 엽니다. 브라우저가 `https://` 로 자동 전환하면 "This site can't be reached" 가 나므로 `http://<EXTERNAL-IP>` 로 직접 입력합니다.

### 3-4. 확인 · 롤백

```bash
argocd app list                                         # SYNC STATUS · HEALTH
argocd app get todo-stg --refresh                       # 머지 직후 바로 반영하고 싶을 때
kubectl get deploy todo-app -n todo-stg -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
kubectl port-forward -n todo-stg svc/todo-app 8082:80   # dev · stg 는 ClusterIP
curl http://localhost:8082/api/greeting
```

- **롤백**: 해당 승격 PR 의 머지 커밋을 `git revert` (GitHub PR 화면의 **Revert** 버튼) → 머지 → Argo CD 가 이전 SHA 로 Sync (prod 는 다시 수동 Sync).
- 클러스터에서 `kubectl set image` 같은 직접 수정은 dev · stg 에서 `selfHeal` 로 되돌려집니다. 변경은 항상 이 저장소의 PR 로 합니다.

### 3-5. 필요한 자격 증명 정리

| 누가 | 무엇에 | 자격 증명 | 권한 |
|---|---|---|---|
| App CI publish | ghcr push | `GITHUB_TOKEN` (자동) | `packages: write` |
| App CI publish | GAR push (선택) | WIF → SA `gha-publisher` | `artifactregistry.writer` |
| App CI promote | 이 저장소에 브랜치 · PR | Secret `CONFIG_REPO_TOKEN` (Fine-grained PAT) | Contents · Pull requests: Read and write |
| Argo CD | 이 저장소 clone | Repository credential (Fine-grained PAT) | Contents: Read-only |
| GKE 노드 | 이미지 pull | 없음 (ghcr · GAR 모두 Public) | — |

---

## 4. App 저장소 promote job 수정 (Kustomize → Helm)

`todo-lab9/.github/workflows/ci-build-promote-publish.yml` 의 **Update newTag (overlays/<env>)** step 을 아래로 바꿉니다. 나머지(PR 생성 step)는 그대로입니다.

```yaml
      - name: Update image.tag (envs/<env>/values.yaml)
        working-directory: config
        run: |
          F="envs/${TARGET_ENV}/values.yaml"
          # 차트 기본값의 이미지 이름과 env.IMAGE 가 다르면 엉뚱한 이미지로 승격되므로 먼저 확인
          REPO=$(yq '.image.repository' charts/todo-app/values.yaml)
          if [ "$REPO" != "$IMAGE" ]; then
            echo "::error file=charts/todo-app/values.yaml::image.repository('${REPO}') 와 env.IMAGE('${IMAGE}') 가 다릅니다."
            exit 1
          fi
          yq -i '.image.tag = strenv(IMAGE_TAG)' "$F"
          cat "$F"
```

`env.IMAGE` 주석의 "overlays/*/kustomization.yaml images[].name" 도 "charts/todo-app/values.yaml 의 image.repository" 로 고칩니다.
