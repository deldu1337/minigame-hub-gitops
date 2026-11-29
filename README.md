# MiniGame Hub GitOps

**Helm · ArgoCD · Kubernetes · GitOps**

MiniGame Hub의 Kubernetes 배포 설정을 관리하는 GitOps 저장소입니다.

Jenkins에서 Docker 이미지를 빌드하고 게시한 뒤 이 저장소의 Helm 이미지 태그를 갱신하면, ArgoCD가 변경 사항을 감지해 Kubernetes 클러스터에 반영합니다.

애플리케이션 소스 코드와 배포 설정을 별도 저장소로 관리하여 CI와 Kubernetes CD의 역할을 분리했습니다.

## 1. 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 프로젝트 | MiniGame Hub |
| 개발 형태 | 개인 프로젝트 |
| 운영 환경 | Rocky Linux 9 VM, k3d 단일 노드 |
| CI | Jenkins |
| 컨테이너 이미지 | Docker Hub |
| 배포 설정 관리 | Helm |
| Kubernetes CD | ArgoCD |
| 배포 대상 | Kubernetes |
| 배포 방식 | GitOps, ArgoCD Auto Sync |
| 주요 검증 | RollingUpdate, Health Probe, Self-Heal |

**관련 저장소**

- [MiniGame Hub - 애플리케이션 및 CI/CD](https://github.com/deldu1337/minigame-hub)
- [MiniGame Hub GitOps - Kubernetes 배포 설정](https://github.com/deldu1337/minigame-hub-gitops)

## 2. GitOps 배포 구조

```text
Developer
   |
   | Git Push / PR Merge
   v
GitHub (minigame-hub)
   |
   v
Jenkins Pipeline
   |
   +-- Checkout / Validate
   +-- Build / Smoke Test
   +-- Docker Image Build & Push
   |       |
   |       v
   |    Docker Hub
   |    deldu1337/minigame-hub:<Git SHA>
   |
   +-- Update GitOps Repository
           |
           | Helm values.yaml 이미지 태그 갱신
           v
GitHub (minigame-hub-gitops)
           |
           | Git 변경 감지
           v
        ArgoCD
           |
           | Auto Sync
           v
    Kubernetes (k3d)
           |
           v
    MiniGame Hub
      Replica: 2
```

### 도구별 역할

| 구성요소 | 역할 |
|---|---|
| Jenkins | 코드 검증, 이미지 게시, GitOps 이미지 태그 갱신 |
| Docker Hub | Git SHA 기반 컨테이너 이미지 저장 |
| GitHub GitOps 저장소 | Kubernetes 배포 설정의 단일 기준(SSOT) |
| Helm | Kubernetes 리소스 템플릿 및 설정값 관리 |
| ArgoCD | Git에 선언된 배포 상태를 클러스터에 동기화 |
| Kubernetes | 컨테이너 실행, RollingUpdate 및 Pod 상태 관리 |

Jenkins는 Kubernetes에 직접 배포 명령을 실행하지 않습니다. Kubernetes 배포는 ArgoCD가 GitOps 저장소의 선언 상태를 기준으로 수행합니다.

## 3. 저장소 구조

```text
minigame-hub-gitops/
├── README.md
├── argocd/
│   └── application.yaml
└── helm/
    └── minigame-hub/
        ├── Chart.yaml
        ├── values.yaml
        └── templates/
            ├── deployment.yaml
            └── service.yaml
```

| 경로 | 설명 |
|---|---|
| `argocd/application.yaml` | ArgoCD Application 및 자동 동기화 정책 |
| `helm/minigame-hub/Chart.yaml` | Helm Chart 메타데이터 |
| `helm/minigame-hub/values.yaml` | 이미지, Replica, Service, 리소스 설정 |
| `helm/minigame-hub/templates/deployment.yaml` | Deployment, RollingUpdate, Health Probe |
| `helm/minigame-hub/templates/service.yaml` | Kubernetes NodePort Service |

## 4. Helm 배포 설정

### values.yaml

현재 Helm Chart의 주요 설정입니다.

```yaml
replicaCount: 2

image:
  repository: deldu1337/minigame-hub
  tag: "f7a0292ecfd9"
  pullPolicy: IfNotPresent

service:
  type: NodePort
  port: 80
  nodePort: 30080

resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    cpu: 300m
    memory: 256Mi
```

- **Replica 2개:** 애플리케이션 Pod의 선언된 개수 유지
- **Git SHA 이미지 태그:** 배포 버전 추적
- **NodePort 30080:** k3d 환경의 Kubernetes Service 노출
- **Resource Requests/Limits:** 컨테이너 자원 요청 및 사용 상한 설정

이미지 태그는 Jenkins가 새 이미지를 게시한 후 GitOps 저장소에 반영합니다.

## 5. ArgoCD Application

`argocd/application.yaml`에 Application 설정을 선언했습니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: minigame-hub
  namespace: argocd

spec:
  project: default

  source:
    repoURL: https://github.com/deldu1337/minigame-hub-gitops.git
    targetRevision: main
    path: helm/minigame-hub
    helm:
      releaseName: minigame-hub

  destination:
    server: https://kubernetes.default.svc
    namespace: minigame-hub

  syncPolicy:
    automated:
      prune: false
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

### 동기화 정책

| 설정 | 값 | 의미 |
|---|---|---|
| `automated` | 활성화 | Git 변경 사항 자동 반영 |
| `selfHeal` | `true` | 클러스터의 실제 상태가 Git 선언 상태와 달라지면 자동 교정 |
| `prune` | `false` | Git에서 제거된 리소스를 자동 삭제하지 않음 |
| `CreateNamespace` | `true` | 대상 Namespace가 없으면 생성 |

## 6. Kubernetes 배포 구성

### RollingUpdate

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

새 버전 배포 과정에서 기존 Pod를 한 번에 종료하지 않도록 설정했습니다.

- `maxSurge: 1`: 갱신 중 최대 1개의 추가 Pod 허용
- `maxUnavailable: 0`: 갱신 중 사용 불가능한 Pod를 허용하지 않도록 설정
- `minReadySeconds: 3`: 준비 상태를 일정 시간 유지해야 사용 가능으로 판단
- `progressDeadlineSeconds: 120`: 배포 진행 제한시간

### Health Probe

| Probe | 확인 경로 | 목적 |
|---|---|---|
| Startup Probe | `/` | 애플리케이션 초기 기동 확인 |
| Readiness Probe | `/games/dodge/game-config.json` | 요청 처리 준비 상태 확인 |
| Liveness Probe | `/` | 실행 중인 컨테이너의 상태 확인 |

Readiness Probe는 단순 메인 페이지가 아니라 게임 설정 JSON 경로를 확인하도록 구성했습니다.

이를 통해 핵심 정적 리소스의 응답 여부를 Pod의 준비 상태 판단에 활용합니다.

## 7. GitOps 배포 절차

`main` 브랜치에 코드 변경이 병합되면 애플리케이션 저장소의 Jenkins Pipeline이 실행됩니다.

1. Jenkins가 소스 코드를 체크아웃하고 검증합니다.
2. Docker 이미지를 생성하고 Git SHA 기반 태그로 Docker Hub에 게시합니다.
3. `scripts/update_gitops.sh`가 GitOps 저장소의 `values.yaml` 이미지 태그를 변경합니다.
4. 변경된 설정을 Git에 커밋하고 푸시합니다.
5. ArgoCD가 Git의 변경 사항을 감지해 Kubernetes에 적용합니다.
6. Jenkins가 ArgoCD 동기화 상태, Deployment 상태, HTTP 응답 및 배포된 SHA를 검증합니다.

애플리케이션 저장소의 Jenkinsfile과 GitOps 저장소의 Helm Chart를 함께 확인하면 전체 배포 흐름을 살펴볼 수 있습니다.

## 8. 동작 검증

### 8-1. ArgoCD Self-Heal

Kubernetes의 Replica 개수를 수동으로 변경하여 GitOps 동기화가 정상적으로 동작하는지 검증했습니다.

**검증 절차**

1. Helm `values.yaml`에 선언된 Replica 개수 2개 확인
2. `kubectl`로 Deployment의 Replica 개수를 3개로 변경
3. ArgoCD가 실제 상태와 Git 선언 상태의 차이를 감지하는지 확인
4. Replica 개수가 다시 2개로 조정되는지 확인

**검증 결과**

수동으로 변경한 Replica 개수가 Git에 선언된 값인 2개로 복원되는 것을 확인했습니다.

### 8-2. Kubernetes Pod 복구

실행 중인 Pod 하나를 삭제하여 Kubernetes의 자동 복구 동작을 확인했습니다.

**검증 내용**

- Pod 삭제 후 ReplicaSet에 의한 신규 Pod 생성 확인
- 최종적으로 Replica 2개가 Ready 상태로 복귀하는지 확인
- Prometheus Blackbox Exporter를 통해 HTTP 응답 상태 관찰

**검증 결과**

Pod 삭제 후 새 Pod가 생성되어 정상 상태로 복귀했으며, 검증 중 Kubernetes 서비스의 HTTP 가용성 지표가 유지되는 것을 확인했습니다.

이 과정의 Pod 재생성은 Kubernetes ReplicaSet의 동작이며, ArgoCD Self-Heal과는 구분됩니다.

## 9. 배포 설정 적용 방법

k3d 또는 Kubernetes 클러스터에 ArgoCD가 설치되어 있고, ArgoCD가 해당 GitHub 저장소에 접근할 수 있어야 합니다.

먼저 Application 리소스를 적용합니다.

```bash
kubectl apply -f argocd/application.yaml
```

ArgoCD Application 상태를 확인합니다.

```bash
kubectl get applications -n argocd
```

Deployment 상태를 확인합니다.

```bash
kubectl get deployments -n minigame-hub
kubectl get pods -n minigame-hub
```

Service를 확인합니다.

```bash
kubectl get svc -n minigame-hub
```

로컬에서 HTTP 응답을 확인하려면 다음과 같이 포트 포워딩할 수 있습니다.

```bash
kubectl port-forward -n minigame-hub svc/minigame-hub 8084:80
```

다른 터미널에서 확인합니다.

```bash
curl -f http://localhost:8084/
```

이 저장소는 **Git을 기준으로 Kubernetes 배포 설정을 관리하고, 변경 사항을 자동으로 반영하는 GitOps 실습 결과물**입니다.

---

**Related Project:** [MiniGame Hub](https://github.com/deldu1337/minigame-hub)
