# ArgoCD & Helm Advanced Patterns

## App of Apps Pattern

The "app of apps" pattern uses one ArgoCD Application to manage other Applications.

### Root Application
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/gitops-repo.git
    path: argocd/applications
    targetRevision: HEAD
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### Child Applications
```
argocd/applications/
├── frontend.yaml
├── backend.yaml
├── monitoring.yaml
└── ingress.yaml
```

## ArgoCD Projects

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: team-backend
  namespace: argocd
spec:
  description: Backend team applications
  sourceRepos:
    - 'https://github.com/org/backend-*'
  destinations:
    - namespace: 'backend-*'
      server: https://kubernetes.default.svc
  clusterResourceWhitelist:
    - group: ''
      kind: Namespace
  namespaceResourceBlacklist:
    - group: ''
      kind: ResourceQuota
  roles:
    - name: developer
      description: Backend developer access
      policies:
        - p, proj:team-backend:developer, applications, get, team-backend/*, allow
        - p, proj:team-backend:developer, applications, sync, team-backend/*, allow
      groups:
        - backend-team
```

## Helm Library Charts

Create reusable template libraries:

```yaml
# Chart.yaml
apiVersion: v2
name: common-lib
type: library
version: 1.0.0
```

```yaml
# templates/_deployment.tpl
{{- define "common-lib.deployment" -}}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "common-lib.fullname" . }}
  labels:
    {{- include "common-lib.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  # ... standard deployment spec
{{- end }}
```

Consume in application charts:
```yaml
# Chart.yaml
dependencies:
  - name: common-lib
    version: "1.x.x"
    repository: "https://charts.example.com"

# templates/deployment.yaml
{{- include "common-lib.deployment" . }}
```

## Multi-Source Applications (ArgoCD 2.6+)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
spec:
  sources:
    - repoURL: https://charts.example.com
      chart: my-chart
      targetRevision: 1.2.3
      helm:
        valueFiles:
          - $values/my-app/values-prod.yaml
    - repoURL: https://github.com/org/config.git
      targetRevision: HEAD
      ref: values
```

## Notification Patterns

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  annotations:
    notifications.argoproj.io/subscribe.on-sync-succeeded.slack: deployments
    notifications.argoproj.io/subscribe.on-sync-failed.slack: deployments
    notifications.argoproj.io/subscribe.on-health-degraded.slack: alerts
```

## Image Updater (ArgoCD)

```yaml
metadata:
  annotations:
    argocd-image-updater.argoproj.io/image-list: app=ghcr.io/org/my-app
    argocd-image-updater.argoproj.io/app.update-strategy: semver
    argocd-image-updater.argoproj.io/app.helm.image-name: image.repository
    argocd-image-updater.argoproj.io/app.helm.image-tag: image.tag
    argocd-image-updater.argoproj.io/write-back-method: git
```

## Helm Post Renderers with Kustomize

```yaml
spec:
  source:
    helm:
      valueFiles:
        - values.yaml
    kustomize:
      patches:
        - target:
            kind: Deployment
            name: my-app
          patch: |
            - op: add
              path: /spec/template/metadata/annotations/sidecar.istio.io~1inject
              value: "true"
```

## Helm Secrets in CI/CD

```yaml
# GitHub Actions - update Helm values and trigger ArgoCD
- name: Update image tag
  run: |
    cd gitops-repo
    yq e '.image.tag = "${{ github.sha }}"' -i apps/my-app/values-production.yaml
    git add .
    git commit -m "chore: update my-app to ${{ github.sha }}"
    git push
```

## Health Assessment Customization

```yaml
# argocd-cm ConfigMap
data:
  resource.customizations.health.argoproj.io_Rollout: |
    hs = {}
    if obj.status ~= nil then
      if obj.status.conditions ~= nil then
        for _, condition in ipairs(obj.status.conditions) do
          if condition.type == "Paused" and condition.status == "True" then
            hs.status = "Suspended"
            hs.message = "Rollout is paused"
            return hs
          end
        end
      end
    end
    hs.status = "Healthy"
    return hs
```

## Environment Promotion Flow

```
Feature Branch → PR → main → dev (auto) → staging (auto) → production (manual approval)

1. Developer pushes to feature branch
2. CI runs tests, builds image, pushes to registry
3. PR merged to main
4. CI updates dev overlay image tag → ArgoCD auto-syncs
5. Promotion PR: dev values → staging values
6. Manual approval → production values updated
7. ArgoCD syncs production
```

## Disaster Recovery

### Backup ArgoCD
```bash
# Export all applications
argocd app list -o json > argocd-apps-backup.json

# Export all projects
kubectl get appprojects -n argocd -o yaml > projects-backup.yaml

# Export ArgoCD config
kubectl get configmap argocd-cm argocd-rbac-cm argocd-cmd-params-cm -n argocd -o yaml > config-backup.yaml
```

### Restore
```bash
# Reinstall ArgoCD
kubectl apply -n argocd -f install.yaml

# Restore config
kubectl apply -f config-backup.yaml
kubectl apply -f projects-backup.yaml

# Re-register repos and clusters
argocd repo add ...
argocd cluster add ...

# Applications will auto-sync from Git (source of truth)
```
