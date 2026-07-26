# racing-match-backend-argocd-deploy-docs

GitOps 배포 매니페스트 저장소.

## 구조

- `Jenkinsfile`, `infra/k8s/{base,overlays}` (Kustomize)

## 흐름

CI → 이미지 push → overlay 커밋 → ArgoCD sync
