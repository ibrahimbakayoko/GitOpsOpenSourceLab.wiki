# 🧭 GitOps Template Lab — Documentation Officielle

Bienvenue dans la documentation complète du **GitOps Template Lab**.  
Ce projet a pour objectif de te guider pas à pas dans la mise en place d’une **infrastructure GitOps complète** avec **Argo CD**, **Kubernetes (K3d/K3s)** et un ensemble de bonnes pratiques **DevSecOps**.

---

## 📘 Table des matières

### 🔹 [1. Introduction & Contexte](Introduction-&-Contexte)
- Qu’est-ce que GitOps ?  
- Principes fondamentaux (déclaratif, automatisé, traçable)  
- Intérêt pour les environnements Kubernetes  
- Présentation du lab et des objectifs pédagogiques  

---

### 🔹 [2. Architecture GitOps](Architecture-GitOps)
- Schéma global de l’architecture  
- Structure du dépôt Git (`apps/`, `environments/`, `argocd/`)  
- Pattern *App of Apps*  
- Rôle des AppProjects et Applications Argo CD  

---

### 🔹 [3. Prérequis](Prérequis)
- Environnement système (Mac, Linux, Windows WSL)  
- Outils nécessaires : Docker, kubectl, k3d/k3s, ArgoCD CLI, Helm  
- Configuration du dépôt Git privé  
- Accès et authentification (SSH Keys, PAT GitHub, tokens ArgoCD)  

---

### 🔹 [4. Structure du dépôt détaillée](Structure-du-dépôt-détaillée)
- Description des répertoires  
- Exemple de manifest `nginx` dans `apps/`  
- Organisation des environnements `dev/` et `prod/`  
- Fichiers `AppProject` et `App of Apps` dans `argocd/`  
- Extensions possibles : `security/`, `observability/`  

---

### 🔹 [5. Déploiement étape par étape](Déploiement-étape-par-étape)
- Création du cluster Kubernetes (K3d ou K3s)  
- Installation et configuration d’Argo CD  
- Déploiement des AppProjects  
- Création et synchronisation de l’App of Apps  
- Vérification via l’interface web et ArgoCD CLI  

---

### 🔹 [6. Sécurité GitOps](Sécurité-GitOps)
- Gestion des secrets avec SealedSecrets / SOPS  
- Signature d’images avec Cosign  
- Scan de vulnérabilités (Trivy, Grype)  
- Politiques de conformité avec Kyverno / OPA  
- RBAC et gestion des accès sur ArgoCD  

---

### 🔹 [7. Observabilité & Monitoring](Observabilité)
- Déploiement de Prometheus & Grafana  
- Monitoring des applications ArgoCD  
- Tableaux de bord GitOps  
- Intégration avec Loki et Alertmanager  

---

### 🔹 [8. CI/CD GitOps](CI-CD)
- Intégration GitHub Actions ou GitLab CI  
- Pipeline complet : build → scan → sign → deploy  
- Synchronisation automatique via ArgoCD webhook  
- Gestion des rollbacks et self-healing  

---

### 🔹 [9. Personnalisation & Extension](Personnalisation-&-Extension)
- Ajouter de nouvelles applications  
- Créer un nouvel environnement (staging, preprod…)  
- Étendre la sécurité et les politiques  
- Intégrer d’autres outils DevSecOps  

---

### 🔹 [10. FAQ & Dépannage](FAQ--Dépannage)
- Erreurs fréquentes Argo CD (OutOfSync, forbidden, missing project)  
- Problèmes de synchronisation Git  
- Diagnostic via CLI et logs  
- Bonnes pratiques de maintenance  

---

### 🔹 [11. Références & Liens utiles](Références)
- Documentation officielle Argo CD  
- Documentation Kubernetes  
- Liens vers SealedSecrets, Kyverno, Trivy, Cosign  
- Recommandations pour aller plus loin  

---

💡 **Résumé :**
- 🧩 Le `README.md` du dépôt → pour une vue d’ensemble rapide  
- 📖 Le **Wiki GitHub** → pour la documentation complète, pédagogique et reproductible  
