# 🌍 Introduction & Contexte

Bienvenue dans le **GitOps Template Lab**, un projet conçu pour t’aider à comprendre, mettre en place et automatiser un flux GitOps complet basé sur **Argo CD**, **Kubernetes**, et les bonnes pratiques **DevSecOps**.  
Ce laboratoire s’inscrit dans une approche pédagogique et reproductible pour maîtriser les concepts modernes de déploiement continu et d’observabilité.

---

## 🎯 Objectifs du Lab

Le **GitOps Template Lab** vise à :

- 🧩 Déployer automatiquement des applications Kubernetes à partir d’un dépôt Git.  
- 🔁 Gérer les environnements (Dev / Prod) via le pattern *App of Apps* d’Argo CD.  
- 🔐 Sécuriser le cycle GitOps avec Trivy, Cosign, Kyverno et SealedSecrets.  
- 📊 Assurer une observabilité complète grâce à Prometheus, Grafana et Loki.  
- 🚀 Fournir un template réutilisable pour tout projet GitOps.

---

## 🧠 Qu’est-ce que GitOps ?

**GitOps** est une approche moderne du DevOps dans laquelle **Git devient la source unique de vérité** pour l’infrastructure et les applications.  

Au lieu d’appliquer manuellement des manifests Kubernetes avec `kubectl`, tout changement est :
1. Commité dans un dépôt Git.
2. Automatiquement détecté par un contrôleur (comme **Argo CD**).
3. Synchronisé sur le cluster Kubernetes.

Ainsi, **chaque modification** de ton infrastructure ou application est :
- Versionnée 📜  
- Traçable 🕵️‍♂️  
- Reproductible 🔄  
- Reversible facilement via `git revert` ⏪

---

## ⚙️ Le rôle d’Argo CD

**Argo CD** est un contrôleur GitOps pour Kubernetes.  
Il compare en continu l’état **déclaré** (dans Git) à l’état **réel** (dans le cluster).

### 🔑 Concepts clés :
| Élément | Description |
|----------|--------------|
| **Application** | Ressource Argo CD qui décrit une app à déployer (source Git, destination cluster). |
| **AppProject** | Regroupe des applications par environnement (dev, staging, prod). |
| **App of Apps** | Une *application racine* qui crée d’autres applications enfants. |
| **Sync** | Action de mise à jour automatique entre Git et le cluster. |
| **Drift Detection** | Argo CD détecte et corrige les écarts entre Git et le cluster. |

---

## 🏗️ Architecture GitOps simplifiée

a faire

---
### 🔁 Fonctionnement général :
1. Argo CD lit les manifests dans `argocd/`.  
2. L’**App of Apps** déploie automatiquement les applications listées dans `environments/dev/` ou `prod/`.  
3. Les manifests des applications se trouvent dans `apps/`.  
4. Toute modification dans Git est détectée et appliquée au cluster en continu.

---

## 🔒 Pourquoi GitOps est une révolution

| Avantage | Description |
|-----------|--------------|
| **Traçabilité totale** | Chaque changement est visible dans l’historique Git. |
| **Sécurité accrue** | Contrôle via PR + signatures + politique Kyverno. |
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

Continue la lecture avec :  
👉 [Architecture GitOps](Architecture-GitOps)  
Tu y découvriras la structure détaillée du dépôt, le rôle de chaque composant et le schéma global du lab.

---

✍️ **Auteur :** Brahima Bakayoko  
🌐 **Projet :** [#DevOpsOpenJourney](https://github.com/bakayokobrahima)  
📅 **Version :** 1.0  
