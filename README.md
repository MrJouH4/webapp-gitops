# webapp-gitops

GitOps repository for the Kubernetes course (Task Session 5). Argo CD watches this repo and deploys it to the `webapp-stack` namespace: a commit is a release, `git revert` is a rollback.

```text
charts/webapp-stack/        Helm chart: FastAPI app, MySQL write + 2 read replicas, NetworkPolicy, PDB, Ingress
environments/dev/values.yaml  only what differs for the dev environment (image tag, readiness path)
argocd/application.yaml     the Argo CD Application "webapp" (auto-sync, prune, self-heal)
```

> The Secret in the chart holds the course's test passwords. In a real project, use Sealed Secrets or External Secrets instead.

Course repo: [Kubernetes-Course-Tasks / Task-5](https://github.com/MrJouH4/Kubernetes-Course-Tasks/tree/main/Task-5)
