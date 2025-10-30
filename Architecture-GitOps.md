# 🏗️ Architecture GitOps

Cette section détaille la structure complète du **GitOps Template Lab**, son schéma logique, et la manière dont les différentes briques (Argo CD, Git, Kubernetes) interagissent.

---

## 🗺️ Schéma global de l’architecture

*(À compléter avec ton diagramme visuel — tu peux le créer sur [diagrams.net](https://app.diagrams.net) ou [Excalidraw](https://excalidraw.com/))*

Voici la logique générale du flux GitOps :  

```bash
   ┌───────────────────────────────┐
   │         Dépôt Git             │
   │ (Source of Truth - manifests) │
   └──────────────┬────────────────┘
                  │
                  ▼
        ┌───────────────────┐
        │     Argo CD       │
        │ (GitOps Operator) │
        └─────────┬─────────┘
                  │
                  ▼
      ┌───────────────────────────┐
      │   Cluster Kubernetes       │
      │ (Applications déployées)  │
      └───────────────────────────┘
```

### 🔁 Fonctionnement général

1. **Les manifests YAML** (déclaratifs) décrivent les ressources Kubernetes à déployer.  
2. **Argo CD** lit le dépôt Git et détecte tout changement.  
3. Il compare l’état déclaré (Git) à l’état réel du cluster.  
4. Si un écart existe, **il synchronise automatiquement** (ou manuellement selon ta config).  

---

## 🗂️ Structure du dépôt Git

La structure du projet GitOps suit une hiérarchie claire et modulaire :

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

### 📁 Description des dossiers

| Dossier | Rôle |
|----------|------|
| `apps/` | Contient les manifests Kubernetes de base (Deployments, Services, ConfigMaps, etc.) pour chaque application. |
| `environments/` | Définit les **Applications Argo CD** à déployer selon les environnements (`dev`, `prod`, etc.). |
| `argocd/` | Contient la configuration d’Argo CD : **AppProjects**, **App of Apps**, et paramètres globaux. |

---

## 🌳 Le pattern “App of Apps”

Le **pattern App of Apps** est une bonne pratique GitOps qui permet de gérer plusieurs applications via **une seule application racine** dans Argo CD.

### 🔧 Exemple :

- L’application racine s’appelle `app-of-apps`
- Elle pointe vers le dossier `environments/dev/apps`
- Ce dossier contient plusieurs fichiers `Application` (ex: `nginx-app.yaml`, `backend-app.yaml`)
- Chaque fichier représente une application enfant déployée sur le cluster

Ainsi :
- Tu n’as qu’à synchroniser **une seule application racine**
- Argo CD crée et synchronise **automatiquement toutes les applications enfants**

### 🧩 Exemple de manifest App of Apps :

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: app-of-apps
  namespace: argocd
spec:
  project: dev
  source:
    repoURL: https://github.com/<ton-user>/gitops-lab.git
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

##🧱 Rôle des AppProjects et Applications Argo CD
🧭 AppProject

Un AppProject définit le périmètre d’un ensemble d’applications :

Quelles sources Git sont autorisées

Quels namespaces et clusters sont accessibles

Quelles ressources peuvent être créées

👉 Exemple : dev-project.yaml

```bash

apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: dev
  namespace: argocd
spec:
  description: "Projet ArgoCD pour l'environnement de développement"
  sourceRepos:
    - https://github.com/<ton-user>/gitops-lab.git
  destinations:
    - namespace: dev
      server: https://kubernetes.default.svc
  clusterResourceWhitelist:
    - group: '*'
      kind: '*'
```

## 🚀 Application

Une Application Argo CD décrit une application spécifique à déployer.
Elle indique :

D’où lire les manifests (repo Git + chemin)

Où les appliquer (cluster + namespace)

Comment gérer la synchronisation

👉 Exemple : nginx-app.yaml

```bash

apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nginx
  namespace: argocd
spec:
  project: dev
  source:
    repoURL: https://github.com/<ton-user>/gitops-lab.git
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

🧭 Et après ?

Passe à la suite 👉 
3. Prérequis & Installation

Tu y trouveras la configuration requise pour ton environnement local et les étapes d’installation d’Argo CD.

✍️ Auteur : Brahima Bakayoko
🌐 Projet : #DevOpsOpenJourney
📅 Version : 1.0
