# Documentation du projet Ansible

## Vue d'ensemble

Ce projet Ansible permet de provisionner et configurer une infrastructure composée de plusieurs groupes de machines : un serveur de base de données, un serveur applicatif et un reverse proxy. La gestion des secrets est assurée via **Ansible Vault**.

---

## Structure du projet

```
projet-ansible/
├── ansible.cfg              # Configuration globale d'Ansible
├── site.yml                 # Playbook principal
├── inventory/
│   ├── hosts.ini            # Inventaire des serveurs
│   └── .ansible_vault_pass  # Fichier de mot de passe Vault (non versionné)
└── roles/
    ├── common/              # Rôle appliqué à tous les hôtes
    ├── database/            # Installation et config de la BDD
    ├── docker/              # Installation de Docker
    ├── db_services/         # Services Docker liés à la BDD
    ├── mytuums_deploy/      # Déploiement de l'application Mytuums
    └── proxy/               # Configuration du reverse proxy
```

---

## Configuration — `ansible.cfg`

| Paramètre              | Valeur                          | Description                                         |
|------------------------|---------------------------------|-----------------------------------------------------|
| `inventory`            | `./inventory/hosts.ini`         | Chemin vers l'inventaire des hôtes                  |
| `interpreter_python`   | `auto_silent`                   | Détection automatique de Python sans avertissement  |
| `vault_password_file`  | `./inventory/.ansible_vault_pass` | Fichier de mot de passe pour déchiffrer les secrets |
| `host_key_checking`    | `False`                         | Désactive la vérification des clés SSH              |
| `roles_path`           | `./roles`                       | Dossier contenant les rôles                         |
| `become`               | `True`                          | Activation de l'élévation de privilèges (sudo)      |
| `become_method`        | `sudo`                          | Méthode d'escalade de privilèges                    |
| `become_user`          | `root`                          | Utilisateur cible pour l'escalade                   |
| `become_ask_pass`      | `False`                         | Pas de demande interactive de mot de passe sudo     |

---

## Playbook principal — `site.yml`

Le fichier `site.yml` orchestre le déploiement en appliquant des rôles différents selon le groupe d'hôtes ciblé.

### Groupes d'hôtes et rôles associés

```
all ──────────────────── common
db ───────────────────── database → docker → db_services
srv-app ──────────────── docker → mytuums_deploy
proxy ────────────────── docker → proxy
```

| Groupe    | Rôles appliqués                        | Description                                              |
|-----------|----------------------------------------|----------------------------------------------------------|
| `all`     | `common`                               | Configuration de base commune à tous les serveurs        |
| `db`      | `database`, `docker`, `db_services`    | Serveur de base de données avec ses services Docker      |
| `srv-app` | `docker`, `mytuums_deploy`             | Serveur applicatif — déploiement de l'app Mytuums        |
| `proxy`   | `docker`, `proxy`                      | Reverse proxy pour exposer les services                  |

---

## Rôles

### `common`
Appliqué à **tous les hôtes**. Contient typiquement : mises à jour système, configuration du fuseau horaire, installation de paquets de base, création d'utilisateurs, etc.

### `database`
Installation et configuration du moteur de base de données (PostgreSQL, MySQL, etc.) sur le groupe `db`.

### `docker`
Installation du daemon Docker et de Docker Compose. Partagé par les groupes `db`, `srv-app` et `proxy`.

### `db_services`
Démarrage des services de base de données conteneurisés (ex : conteneur DB, pgAdmin, sauvegardes…).

### `mytuums_deploy`
Déploiement de l'application **Mytuums** via Docker sur `srv-app` (pull d'images, configuration, démarrage des conteneurs).

### `proxy`
Configuration du reverse proxy (Nginx, Traefik, Caddy…) pour router le trafic entrant vers les bons services.

---

## Sécurité

- Les secrets (mots de passe, clés API, tokens) sont chiffrés avec **Ansible Vault**.
- Le fichier `.ansible_vault_pass` **ne doit pas être versionné** (à ajouter dans `.gitignore`).
- La vérification des clés SSH (`host_key_checking`) est désactivée : à activer en production si les empreintes sont connues.

---

## Utilisation

### Lancer le playbook complet

```bash
ansible-playbook site.yml
```

### Cibler un groupe spécifique

```bash
ansible-playbook site.yml --limit db
ansible-playbook site.yml --limit srv-app
ansible-playbook site.yml --limit proxy
```

### Vérifier sans appliquer (dry-run)

```bash
ansible-playbook site.yml --check
```

### Chiffrer un fichier de variables avec Vault

```bash
ansible-vault encrypt roles/<role>/vars/secrets.yml
```
