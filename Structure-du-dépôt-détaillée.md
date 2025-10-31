# 🗂️ 4. Structure du dépôt détaillée

Cette section présente la **structure complète du dépôt GitOps**, la signification de chaque dossier et leur rôle dans le lab.  
L’objectif est de permettre à toute personne de **comprendre et reproduire le modèle GitOps** de manière claire et professionnelle.

---

## 🧭 Vue d’ensemble du dépôt

```bash
gitops-lab/
│
├── apps/
│ ├── nginx/
│ │ ├── deployment.yaml
│ │ └── service.yaml
│ ├── backend/
│ └── frontend/
│
├── environments/
│ ├── dev/
│ │ └── apps/
│ │ ├── nginx-app.yaml
│ │ └── backend-app.yaml
│ ├── prod/
│ │ └── apps/
│ │ ├── nginx-app.yaml
│ │ └── backend-app.yaml
│
└── argocd/
├── dev-project.yaml
├── prod-project.yaml
└── app-of-apps.yaml
```

---

## 🧩 1️⃣ Dossier `apps/` — Définition des applications

Contient les **manifests Kubernetes purs** : Deployments, Services, ConfigMaps, etc.  
Chaque dossier correspond à une application indépendante.

### 📄 Exemple : `apps/nginx/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```
📄 Exemple : apps/nginx/service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
  namespace: dev
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
💡 Chaque application peut être réutilisée dans plusieurs environnements (dev, prod) via Argo CD.
```

## 🌍 2️⃣ Dossier environments/ — Déploiement par environnement
Contient les Applications Argo CD qui déploient les manifests des apps dans les namespaces correspondants.

Dev
```bash
environments/dev/apps/
├── nginx-app.yaml
└── backend-app.yaml
```
Prod
```bash
environments/prod/apps/
├── nginx-app.yaml
└── backend-app.yaml
```
Exemple : environments/dev/apps/nginx-app.yaml
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nginx-dev
  namespace: argocd
spec:
  project: dev
  source:
    repoURL: git@github.com:ton-user/gitops-lab.git
    targetRevision: main
    path: apps/nginx
  destination:
    server: https://kubernetes.default.svc
    namespace: dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

## 🧱 3️⃣ Dossier argocd/ — AppProjects et App of Apps
Ce répertoire contient les projets Argo CD et l’application racine qui déploie toutes les applications enfants.

📄 argocd/dev-project.yaml
```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: dev
  namespace: argocd
spec:
  description: "Projet ArgoCD pour l'environnement de développement"
  sourceRepos:
    - git@github.com:ton-user/gitops-lab.git
  destinations:
    - namespace: dev
      server: https://kubernetes.default.svc
  clusterResourceWhitelist:
    - group: '*'
      kind: '*'
```
📄 argocd/app-of-apps.yaml

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root-app
  namespace: argocd
spec:
  project: dev
  source:
    repoURL: git@github.com:ton-user/gitops-lab.git
    targetRevision: main
    path: environments/dev/apps
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

💡 Le pattern App of Apps permet de centraliser la gestion et le déploiement automatique de toutes les applications d’un environnement.

## 🛡️ 4️⃣ Extensions à venir
Pour enrichir le projet, tu peux ajouter des dossiers spécifiques :

security/
Politiques Kyverno, SealedSecrets, Trivy, Cosign

Objectif : sécurité, conformité, signatures et scans d’images

observability/
Manifests pour Prometheus, Grafana, Loki, Alertmanager

Objectif : monitoring complet de l’infrastructure et des applications

✅ Résumé rapide
Dossier	Rôle principal
apps/	Manifests Kubernetes des applications
environments/	Applications Argo CD par environnement
argocd/	AppProjects et App of Apps
security/	Sécurité et conformité DevSecOps
observability/	Monitoring et dashboards

🧭 Et après ?
👉 Passe à 5. Déploiement étape par étape pour installer ton cluster, Argo CD et synchroniser les applications automatiquement.

✍️ Auteur : Brahima Bakayoko
🌐 Projet : #DevOpsOpenJourney
📅 Version : 1.0

