# ⚙️ Odoo – Installation et paramétrage initial

[⬅️ Retour aux projets ERP](../../README.md)

## 🎯 Objectif

Déployer une solution ERP autonome, accessible localement et à distance, permettant de travailler sur plusieurs environnements métiers indépendants.

---

## 🖥️ Environnement technique

| Composant | Configuration |
|---|---|
| Serveur physique | Lenovo ThinkCentre Tiny – SRV01 |
| Système | Ubuntu |
| ERP | Odoo 19 Community |
| Base de données | PostgreSQL 15 |
| Conteneurisation | Docker / Docker Compose |
| Persistance des données | Volumes Docker |
| Port applicatif | 8069 |
| VPN | Tailscale |

---

## 1. Installation et déploiement

- Installation et configuration d'Ubuntu
- Installation de Docker et Docker Compose
- Configuration des conteneurs Odoo et PostgreSQL
- Création des volumes persistants
- Démarrage et vérification des services

### 🖥️ Installation et administration du serveur Ubuntu

Accès au serveur physique SRV01 depuis un poste Windows via RDP.

<img src="./1-parametrage/Photos/RDP-masque.webp" width="800">

### 🐳 Déploiement Docker

Organisation de l'environnement d'hébergement Odoo.

<img src="./1-parametrage/Photos/docker.webp" width="800">

### 🔐 Configuration du VPN Tailscale

Configuration du serveur SRV01 pour l'accès distant sécurisé.

<img src="./1-parametrage/Photos/tailscale-masque.webp" width="800">

### Accès multiplateforme

Vérification des équipements connectés au réseau VPN :
Linux, macOS, Android et iOS.

<img src="./1-parametrage/photos/tailscale-status-masque.webp" width="800">

---
---

## 2. Paramétrage fonctionnel initial

- Création des bases de données
- Configuration des entreprises
- Paramétrage de la langue et de la devise
- Gestion des utilisateurs et des droits d'accès
- Installation des modules métiers
- Personnalisation de l'interface

### 📷 Captures d'écran

---

## 3. Accès distant et sécurisation

- Installation et configuration de Tailscale
- Accès sécurisé depuis Windows et macOS
- Accès mobile depuis Android et iOS
- Accès aux applications sans exposition directe du port Odoo sur Internet

### 📷 Captures d'écran

---

## 4. Environnements métiers

| Base | Finalité |
|---|---|
| VTC | Gestion d'une activité individuelle de transport VTC |
| Restaurant | Gestion d'un établissement de restauration |
| Transport | Gestion d'une entreprise de transport de voyageurs |

Chaque environnement dispose de sa propre base de données et d'un paramétrage adapté à son activité.

---

## 📋 État d'avancement

| Étape | Statut |
|---|---|
| Installation Ubuntu | 🟢 Fonctionnel |
| Déploiement Docker | 🟢 Fonctionnel |
| Odoo et PostgreSQL | 🟢 Fonctionnel |
| Accès VPN Tailscale | 🟢 Fonctionnel |
| Paramétrage métier | 🟡 En cours |
| Documentation | 🟡 En cours |
