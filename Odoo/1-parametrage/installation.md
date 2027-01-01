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

### 📷 Captures d'écran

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
