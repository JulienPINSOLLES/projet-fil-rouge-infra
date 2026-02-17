# 📘 Documentation Infrastructure MyTuums — Production

*Dernière mise à jour : 12 avril 2026*

---

## 🏗️ Architecture Globale

```
Internet / Cloudflare
        │
        ▼ (192.168.1.250)
┌─────────────────────┐
│      srv-proxy       │  Traefik v3 + CrowdSec
│    (10.10.10.1)      │  Gateway réseau + TLS
└──────────┬──────────┘
           │ (10.10.10.0/24)
    ┌──────┴──────┐
    │             │
    ▼             ▼
┌──────────┐  ┌────────────────────────┐
│ srv-app  │  │        srv-db          │
│(.10.10.12)│  │      (.10.10.13)       │
│ Frontend │  │ PostgreSQL 17 (natif)  │
│ Backend  │  │ Redis      (Docker)    │
└──────────┘  │ Tempo      (Docker)    │
              │ Disque RAID : 1 To     │
              └────────────────────────┘
```

### Rôle de chaque serveur

| Serveur | IP | Rôle | Disque données |
|---|---|---|---|
| `srv-proxy` | `10.10.10.1` / `192.168.1.250` | Reverse Proxy (Traefik), WAF (CrowdSec), TLS | — |
| `srv-app` | `10.10.10.12` | Frontend (Vite), Backend (Fastify) | Disque OS 30 Go |
| `srv-db` | `10.10.10.13` | PostgreSQL 17, Redis, Tempo | **RAID 1 To** monté sur `/var/lib/postgresql` |

---

## 📁 Structure des fichiers Docker Compose

Quatre fichiers à la racine du repo, correspondant chacun à une couche :

| Fichier | Déployé sur | Contenu |
|---|---|---|
| `docker-compose.yml` | Local / CI build | Web + Backend avec sections `build` |
| `docker-compose.deploy.yml` | `srv-app` | Web + Backend via images CI immuables uniquement |
| `docker-compose.db.yml` | `srv-db` | Redis + Tempo |
| `docker-compose.infra.yml` | Local (dev) | Infra seule pour le workflow `npm run dev` (Postgres, Redis, Azurite, Prometheus, Grafana, Tempo) |

> [!NOTE]
> Ansible copie directement `docker-compose.db.yml` depuis la racine du repo vers `/opt/db_services/docker-compose.yml` sur `srv-db`. Aucun template dupliqué.

---

## 🚀 Déploiement

### Modèle retenu

- **GitLab CI** : build, test, package, push des images `web` et `backend` taggées avec le commit SHA.
- **Ansible** : seul orchestrateur de déploiement sur `srv-app`, `srv-db` et `srv-proxy`.
- **srv-app** : ne build jamais l'application; il ne fait que `pull`, `up --no-build`, puis la migration DB.

### Prérequis

- Ansible installé sur la machine de contrôle (`/mnt/mytuums/ansible`)
- Accès SSH configuré vers les 3 VMs
- Fichier de mot de passe Vault disponible (voir section Sécurité)

### Commandes de déploiement

```bash
# Déployer toute l'infra (DB + App + Proxy)
cd /mnt/mytuums/ansible
LC_ALL=C.UTF-8 ansible-playbook site.yml --vault-password-file inventory/.ansible_vault_pass

# Déployer uniquement l'application (le plus courant)
LC_ALL=C.UTF-8 ansible-playbook site.yml --limit srv-app --vault-password-file inventory/.ansible_vault_pass -e deploy_image_tag=<commit_sha>

# Déployer uniquement les services de données (Redis, Tempo)
LC_ALL=C.UTF-8 ansible-playbook site.yml --limit srv-db --vault-password-file inventory/.ansible_vault_pass

# Déployer uniquement le proxy (changement de routage Traefik)
LC_ALL=C.UTF-8 ansible-playbook site.yml --limit srv-proxy --vault-password-file inventory/.ansible_vault_pass
```

### Ce que fait le déploiement sur srv-app

1. **Copie du compose de déploiement** : `docker-compose.deploy.yml` est envoyé sur `srv-app` comme `docker-compose.yml`
2. **Génération du `.env.prod`** : Ansible injecte les variables du Vault dans le template `env.j2`
3. **Login registry** : optionnel si des credentials de registre sont fournis
4. **Pull des images CI** : Ansible tire `web` et `backend` avec le tag exact `deploy_image_tag`
5. **Démarrage de la stack** : `docker compose up -d --no-build` pour empêcher tout build local
6. **Migration DB** : `drizzle-kit push` via `docker compose exec`

> [!NOTE]
> Le pipeline GitLab ne SSH plus vers `srv-app`. Le déclenchement du déploiement se fait via Ansible avec un `deploy_image_tag` explicite.

### Ce que fait le déploiement sur srv-db

1. **Installation Docker** (si absent)
2. **Création des dossiers** sur le disque RAID (`/var/lib/postgresql/docker-data`)
3. **Copie** de `docker-compose.db.yml` vers `/opt/db_services/docker-compose.yml`
4. **Démarrage des services** : Redis + Tempo

---

## 🔒 Sécurité — Ansible Vault

Tous les secrets sont chiffrés dans un coffre-fort Ansible Vault. **Aucun secret ne se trouve en clair dans le dépôt Git.**

### Fichiers clés

| Fichier | Description |
|---|---|
| `ansible/inventory/group_vars/all/vault.yml` | Coffre-fort chiffré (commité dans Git) |
| `ansible/inventory/.ansible_vault_pass` | Mot de passe de déchiffrement (**PAS dans Git**) |

### Contenu du Vault

- Credentials DB PostgreSQL (`vault_db_user`, `vault_db_pass`, `vault_db_name`)
- `vault_better_auth_secret`
- `vault_resend_api_key` (envoi d'emails)
- `vault_riot_api_key`
- OAuth : `vault_discord_*`, `vault_google_*`, `vault_twitch_*`
- Proxy : `vault_cf_dns_api_token`, `vault_crowdsec_bouncer_api_key`
- Monitoring : `vault_grafana_admin_password`
- Blob Storage : `vault_azure_storage_connection_string`
- Registry privé (optionnel) : `vault_container_registry_server`, `vault_container_registry_user`, `vault_container_registry_password`

### Commandes utiles

```bash
# Voir le contenu du vault
LC_ALL=C.UTF-8 ansible-vault view ansible/inventory/group_vars/all/vault.yml \
  --vault-password-file ansible/inventory/.ansible_vault_pass

# Modifier un secret
LC_ALL=C.UTF-8 ansible-vault edit ansible/inventory/group_vars/all/vault.yml \
  --vault-password-file ansible/inventory/.ansible_vault_pass
```

> [!CAUTION]
> Le fichier `.ansible_vault_pass` n'est **jamais** commité dans Git (protégé par `.gitignore`). Sauvegarde-le dans Bitwarden.

---

## 💾 Stockage — Disque RAID 1 To sur srv-db

Le disque `/dev/sdb` (1000 Go) est monté sur `/var/lib/postgresql` via `/etc/fstab`.

| Chemin | Contenu |
|---|---|
| `/var/lib/postgresql/17/main` | Données PostgreSQL 17 |
| `/var/lib/postgresql/docker-data/redis` | Données Redis (persistance AOF) |
| `/var/lib/postgresql.old` | Sauvegarde pré-migration (supprimable) |

```bash
# Vérifier l'espace disque sur srv-db
LC_ALL=C.UTF-8 ansible -i inventory/hosts.ini srv-db -m shell -a "df -h /var/lib/postgresql" -b
```

---

## 🛡️ Proxy — Traefik & CrowdSec

### Routage (dynamic.yml)

| Domaine | PathPrefix | Destination |
|---|---|---|
| `mytuums.fr`, `mytuums.com`, `tuums.fr` | `/api`, `/trpc`, `/ws` | Backend `:4000` |
| `mytuums.fr`, `mytuums.com`, `tuums.fr` | `/` (tout le reste) | Frontend `:3000` |
| `traefik.gabrieldebure.com` | `/` | Dashboard Traefik (interne) |
| `dev.mytuums.com`, `dev.mytuums.fr` | `/api`, `/trpc`, `/ws` | Backend Dev `:4000` ⚠️ **(en attente de srv-app-dev)** |
| `dev.mytuums.com`, `dev.mytuums.fr` | `/` | Frontend Dev `:3000` ⚠️ **(en attente de srv-app-dev)** |

### Certificats TLS

- Générés automatiquement via **Let's Encrypt** (DNS Challenge Cloudflare)
- Token CF stocké dans le Vault (`vault_cf_dns_api_token`)
- Email ACME : `ops@mytuums.fr`

---

## ⚙️ Variables d'Environnement Production

```bash
# Backend
BETTER_AUTH_URL=https://mytuums.fr/api/auth
DATABASE_URL=postgresql://...@10.10.10.13:5432/mytuums_prod
REDIS_URL=redis://10.10.10.13:6379
CORS_ORIGINS=https://mytuums.fr,https://mytuums.com,https://tuums.fr
AZURE_STORAGE_CONNECTION_STRING=DefaultEndpointsProtocol=https;AccountName=...;AccountKey=...;EndpointSuffix=core.windows.net
RESEND_API_KEY=...
RIOT_API_KEY=...
DISCORD_CLIENT_ID/SECRET=...
GOOGLE_CLIENT_ID/SECRET=...
TWITCH_CLIENT_ID/SECRET=...

# Frontend (build-time)
VITE_API_URL=https://mytuums.fr
VITE_WS_URL=wss://mytuums.fr/ws
```

`VITE_API_URL` et `VITE_WS_URL` sont aussi définies comme variables CI dans `.gitlab-ci.yml` avec ces valeurs par défaut. Si tu veux des images frontend différentes par environnement, remplace-les par des variables GitLab scopees par environnement ou des jobs de build separes.

---

## 🔑 OAuth — Redirect URIs de Production

| Provider | Redirect URI | Console |
|---|---|---|
| **Google** | `https://mytuums.fr/api/auth/callback/google` | console.cloud.google.com |
| **Discord** | `https://mytuums.fr/api/auth/callback/discord` | discord.com/developers |
| **Twitch** | `https://mytuums.fr/api/auth/callback/twitch` | dev.twitch.tv/console |

---

## 🆘 Commandes de Diagnostic Rapide

```bash
# Conteneurs sur srv-app
LC_ALL=C.UTF-8 ansible -i inventory/hosts.ini srv-app -m shell -a "docker ps" -b

# Conteneurs sur srv-db (Redis, Tempo)
LC_ALL=C.UTF-8 ansible -i inventory/hosts.ini srv-db -m shell -a "docker ps" -b

# Logs Backend
LC_ALL=C.UTF-8 ansible -i inventory/hosts.ini srv-app -m shell -a "docker logs mytuums-backend-1 --tail 50" -b

# Tester la connexion Redis depuis le backend
LC_ALL=C.UTF-8 ansible -i inventory/hosts.ini srv-app -m shell \
  -a "docker exec mytuums-backend-1 node -e \"const r=require('net');const s=r.createConnection(6379,'10.10.10.13');s.on('connect',()=>{console.log('Redis OK');s.destroy()})\"" -b

# Vérifier l'espace disque RAID sur srv-db
LC_ALL=C.UTF-8 ansible -i inventory/hosts.ini srv-db -m shell -a "df -h /var/lib/postgresql" -b

# Voir les logs Traefik
LC_ALL=C.UTF-8 ansible -i inventory/hosts.ini srv-proxy -m shell \
  -a "docker logs traefik --tail 50" -b

# Checker un utilisateur en base
LC_ALL=C.UTF-8 ansible -i inventory/hosts.ini srv-db -m shell \
  -a "sudo -u postgres psql -d mytuums_prod -c 'SELECT email, email_verified FROM \"user\";'" -b
```
