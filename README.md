# k8s-gitops-demo

This repository demonstrates a simple GitOps setup with Argo CD on a local Minikube cluster.

Components:
- Reusable Helm chart for simple HTTP services in `charts/service/`.
- Environment values in `envs/dev/` for three services: `user-svc`, `order-svc`, `billing-svc`.
- Argo CD Applications (App-of-Apps) in `argocd/apps/`.

Ingress controller isolation:
- Ingress resources use `ingressClassName: nginx-trial` and include the annotation `nginx-trial: "true"` (annotation is optional for current controller but kept for clarity).
- The ingress controller is exposed via NodePort; access by setting the Host header and calling the NodeIP:NodePort.

Quick start:
1) Replace REPO URL placeholders in `argocd/apps/*.yaml` with your GitHub repository URL.
2) Push this repository to GitHub.
3) Register the repo in Argo CD and apply the `root-app`:
   ```powershell
   argocd repo add https://github.com/<you>/k8s-gitops-demo.git --username <gh-username> --password <gh-token-or-pass>
   kubectl apply -n argocd -f argocd/apps/root-app.yaml
   ```
4) Argo CD will deploy the three services into the `apps` namespace. Test via your ingress controller NodePort using Host headers:
   - user:  Host: user.local
   - order: Host: order.local
   - billing: Host: billing.local
