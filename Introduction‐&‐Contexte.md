# 🌍 Introduction & Contexte

Bienvenue dans le **GitOps Template Lab**, un projet conçu pour t’aider à comprendre, mettre en place et automatiser un flux **GitOps complet** basé sur **Argo CD**, **Kubernetes** et les bonnes pratiques **DevSecOps**.  
Ce laboratoire s’inscrit dans une approche pédagogique et reproductible pour maîtriser les concepts modernes de déploiement continu et d’observabilité.

---

## 🎯 Objectifs du Lab

Le **GitOps Template Lab** vise à :

- 🧩 Déployer automatiquement des applications Kubernetes à partir d’un dépôt Git.  
- 🔁 Gérer plusieurs environnements (Dev / Prod) via le pattern *App of Apps* d’Argo CD.  
- 🔐 Sécuriser le cycle GitOps avec **Trivy**, **Cosign**, **Kyverno** et **SealedSecrets**.  
- 📊 Assurer une observabilité complète grâce à **Prometheus**, **Grafana** et **Loki**.  
- 🚀 Fournir un **template réutilisable** pour tout projet GitOps.

---

## 🧠 Qu’est-ce que GitOps ?

**GitOps** est une approche moderne du DevOps dans laquelle **Git devient la source unique de vérité** pour ton infrastructure et tes applications.  

Au lieu d’appliquer manuellement des manifests avec `kubectl`, tout changement est :  
1. Commité dans un dépôt Git  
2. Détecté automatiquement par un contrôleur (comme Argo CD)  
3. Synchronisé sur le cluster Kubernetes  

Cela permet d’avoir un système :  
- 📜 **Versionné** — chaque modification est historisée  
- 🕵️‍♂️ **Traçable** — on sait qui a changé quoi  
- 🔄 **Reproductible** — n’importe quel état peut être restauré  
- ⏪ **Réversible** — un simple `git revert` restaure la version précédente  

---

## ⚙️ Principes fondamentaux du GitOps

| Principe | Description |
|-----------|-------------|
| **Déclaratif** | L’état souhaité du système est défini dans des manifests (YAML) versionnés dans Git. |
| **Automatisé** | Un contrôleur (Argo CD) compare et synchronise automatiquement le cluster à partir du dépôt. |
| **Traçable** | Toute modification passe par Git : commits, PR, approbations, rollback. |
| **Idempotent** | Réappliquer plusieurs fois la même configuration ne crée pas d’incohérence. |
| **Sécurisé** | Les politiques (Kyverno), signatures (Cosign) et secrets chiffrés (SealedSecrets) garantissent l’intégrité du flux. |

---

## ☸️ Intérêt pour les environnements Kubernetes

GitOps s’intègre naturellement à Kubernetes car :
- Kubernetes est **nativement déclaratif** (les manifests décrivent l’état souhaité).  
- Les contrôleurs comme Argo CD **surveillent en continu** cet état et le corrigent.  
- Cela permet de **gérer plusieurs environnements** (Dev, Staging, Prod) depuis un même dépôt Git.  
- Les équipes bénéficient d’une **traçabilité complète** et d’un **contrôle de version** des déploiements.

---

## ⚙️ Le rôle d’Argo CD

**Argo CD** est le cœur de l’automatisation GitOps : il compare en continu l’état déclaré (Git) à l’état réel (cluster).

| Élément | Description |
|----------|-------------|
| **Application** | Ressource Argo CD qui décrit une app à déployer (source Git, destination cluster). |
| **AppProject** | Regroupe des applications par environnement (dev, staging, prod). |
| **App of Apps** | Une application racine qui crée d’autres applications enfants. |
| **Sync** | Action de mise à jour automatique entre Git et le cluster. |
| **Drift Detection** | Détection et correction automatique des écarts entre Git et le cluster. |

---

## 🧱 Architecture GitOps simplifiée

*(à compléter avec ton schéma d’architecture)*  

> 🔁 Fonctionnement général :
> - Argo CD lit les manifests dans `argocd/`
> - L’App of Apps déploie automatiquement les apps listées dans `environments/dev` ou `prod`
> - Toute modification Git est détectée et appliquée au cluster

---

## 🔒 Pourquoi GitOps est une révolution

| Avantage | Description |
|-----------|-------------|
| **Traçabilité totale** | Chaque changement est visible dans l’historique Git. |
| **Sécurité accrue** | Contrôle via PR + signatures + politiques Kyverno. |
| **Reproductibilité** | Recréation complète d’un environnement à partir du dépôt. |
| **Rollback instantané** | Un simple `git revert` restaure l’état précédent. |
| **Automatisation native** | Argo CD applique automatiquement les changements validés. |

---

## 🚀 Stack technique du Lab

| Domaine | Outils |
|----------|--------|
| **Orchestration & Conteneurs** | Kubernetes (K3d / K3s), Docker |
| **GitOps Controller** | Argo CD |
| **Infrastructure as Code** | Terraform, Ansible |
| **Sécurité DevSecOps** | Trivy, Kyverno, Cosign, SealedSecrets |
| **Observabilité** | Prometheus, Grafana, Loki, Alertmanager |
| **CI/CD** | GitHub Actions ou GitLab CI |
| **Packaging applicatif** | Helm, Kustomize |

---

## 🧭 Et après ?

Continue avec 👉 **[Architecture GitOps](./Architecture-GitOps)**  
Tu y découvriras la structure détaillée du dépôt, le rôle de chaque composant et le schéma global du lab.

---

## ✍️ Auteur & Références

**Auteur :** Brahima Bakayoko  
**Projet :** #DevOpsOpenJourney  
**Version :** 1.0  
