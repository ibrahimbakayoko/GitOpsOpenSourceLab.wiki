# ⚙️ 3. Prérequis & Installation

Cette section décrit les prérequis techniques nécessaires à l’exécution du **GitOps Template Lab**, ainsi que les étapes d’installation d’un environnement local ou cloud compatible avec Argo CD.

---

## 🧩 Objectif de cette section

À la fin de cette page, tu sauras :
- Créer ton cluster Kubernetes (local avec K3d ou distant sur EKS/GKE).
- Installer Argo CD.
- Préparer le dépôt Git privé contenant tes manifests GitOps.
- Vérifier que tout est prêt pour la mise en place du pattern **App of Apps**.

---

## 🧠 Prérequis techniques

### 🧰 Outils nécessaires

| Outil | Version recommandée | Rôle |
|--------|----------------------|------|
| **Docker** | ≥ 24.x | Moteur de conteneurs pour K3d ou Minikube |
| **kubectl** | ≥ 1.29 | CLI pour interagir avec le cluster Kubernetes |
| **K3d** | ≥ 5.6 | Cluster Kubernetes léger basé sur Docker |
| **Helm** | ≥ 3.13 | Gestionnaire de paquets pour Kubernetes |
| **Argo CD CLI** | ≥ 2.11 | Ligne de commande pour gérer Argo CD |
| **Git** | ≥ 2.40 | Gestion des sources et du dépôt GitOps |
| **Terraform / Ansible (optionnel)** | Dernière stable | Pour provisionner l’infrastructure si cloud |
| **Trivy / Cosign / Kyverno (optionnel)** | Dernière stable | Sécurité DevSecOps (scan, signature, policy) |

💡 *Sur macOS, tous ces outils peuvent être installés via `brew install <outil>`.*

---

## 🔒 Préparation du dépôt Git

Crée un **dépôt privé** sur GitHub ou GitLab, par exemple :

```bash
Nom du repo : gitops-lab
Visibilité  : Privé
```

Clone-le localement :

```bash
git clone git@github.com:<ton-user>/gitops-lab.git
cd gitops-lab
```


Structure initiale (vide) :

```bash
gitops-lab/
├── apps/
├── environments/
└── argocd/
```
## 🚀 Installation du cluster Kubernetes (local)

Option 1️⃣ : via K3d (recommandé)

K3d permet de créer un cluster Kubernetes en quelques secondes.

```bash
# Création d’un cluster K3d
k3d cluster create gitops-lab \
  --servers 1 \
  --agents 2 \
  --port 8080:80@loadbalancer \
  --port 8443:443@loadbalancer \
  --k3s-arg "--disable=traefik@server:0"
```

## Vérifie le cluster
```bash
kubectl get nodes
```
```bash
Résultat attendu :

NAME                  STATUS   ROLES                  AGE   VERSION
k3d-gitops-lab-server-0   Ready    control-plane,master   1m    v1.29.x
k3d-gitops-lab-agent-0    Ready    <none>                 1m    v1.29.x

```

➡️ Ce dépôt servira de source unique de vérité (Single Source of Truth) pour Argo CD.

Option 2️⃣ : via un cluster Cloud (EKS, GKE, AKS)

Tu peux également déployer un cluster via Terraform :

cd terraform/
terraform init
terraform apply -auto-approve


➡️ Puis configure ton kubeconfig :

```bash
aws eks update-kubeconfig --name gitops-lab
```

🧭 Installation d’Argo CD
1️⃣ Déployer Argo CD dans le cluster

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

2️⃣ Vérifier le déploiement
```bash
kubectl get pods -n argocd
```

Résultat attendu :
```bash
NAME                                  READY   STATUS    RESTARTS   AGE
argocd-server-7c7b45bdbd-hb4m8        1/1     Running   0          1m
argocd-repo-server-54f46b78d9-tw4k9   1/1     Running   0          1m
argocd-application-controller-6dc6f   1/1     Running   0          1m
```
🌐 Accès à l’interface web Argo CD

Expose le service Argo CD via un port local :
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Accède à l’interface :
👉 https://localhost:8080

Identifiants par défaut
# Récupère le mot de passe admin
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

Utilisateur : admin

Mot de passe : (le résultat de la commande ci-dessus)

🧩 Vérification finale

Test rapide de connexion CLI :
```bash
argocd login localhost:8080 --username admin --password <motdepasse> --insecure
```

Si tout fonctionne, Argo CD est installé et prêt à synchroniser ton dépôt GitOps.

🧭 Et après ?

👉 Passe à la suite : 4. Structure du dépôt détaillée

Tu y découvriras comment organiser proprement les manifests dans apps/, environments/ et argocd/.

✍️ Auteur : Brahima Bakayoko
🌐 Projet : #DevOpsOpenJourney
📅 Version : 1.0
