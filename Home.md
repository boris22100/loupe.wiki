# Bienvenue sur le Wiki de Loupe

**Loupe** est un outil d'observabilité auto-hébergé, léger (binaire statique Go + SQLite WAL, image Docker `FROM scratch`, frontend `< 150 Ko` sans CDN), conforme **WCAG 2.1 AA** et pensé pour fonctionner aussi bien en local qu'en multi-nœuds via des **agents Push**.

---

## 1. Installation du serveur Loupe (Docker Compose)

Crée un répertoire dédié et ajuste les permissions pour l'utilisateur non privilégié du conteneur (`UID 1000`) :

```bash
mkdir -p ~/loupe/{config,data} && cd ~/loupe
sudo chown -R 1000:1000 config data
```

### Fichier `.env`

```env
LOUPE_ADMIN_PASS=choisis-un-mot-de-passe-robuste
LOUPE_STATUT_HOST=statut.example.org
```

### Fichier `docker-compose.yml`

```yaml
services:
  loupe:
    image: ghcr.io/boris22100/loupe:latest
    container_name: loupe
    restart: unless-stopped
    env_file:
      - .env
    ports:
      - "127.0.0.1:8070:8080"
    volumes:
      - ./config:/app/config
      - ./data:/app/data
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/host/rootfs:ro
```

Démarre le service et vérifie sa santé :

```bash
docker compose up -d
curl -s http://127.0.0.1:8070/sante
```

> **Reverse proxy (SSE) :** désactive la mise en tampon (*buffering*) et la compression sur `/api/flux` et `/api/statut/flux` pour garantir les mises à jour temps réel.

---

## 2. Configurer ses sondes dans `/admin`

1. Ouvre `https://loupe.example.org/admin` et connecte-toi avec `LOUPE_ADMIN_PASS`.
2. Crée tes groupes (`INFRASTRUCTURE`, `SERVICES WEB`, `RÉSEAU & DNS`, etc.) et ajoute tes sondes (HTTP/HTTPS, TCP, ICMP, DNS, Certificat TLS, AdGuard Home, Docker, Système, Températures, Pangolin, Agent Push).
3. Ajuste si besoin la **Rétention (j)** (`1` à `365` jours, `30` par défaut) : Loupe conserve la haute résolution sur 7 jours puis agrège automatiquement par heure (`min`/`moy`/`max`).
4. Clique sur **Enregistrer et appliquer** : la configuration est écrite de façon atomique dans `config/loupe.yml` (en préservant les variables `${...}` de `.env`) et rechargée à chaud sans redémarrer le conteneur.

---

## 3. Exposer une page de statut publique dédiée (`LOUPE_STATUT_HOST`)

Pour servir la page de statut publique directement à la racine d'un domaine dédié (ex. `https://statut.example.org/`) :

1. Définis `LOUPE_STATUT_HOST=statut.example.org` dans `.env` et recrée le conteneur (`docker compose up -d --force-recreate`).
2. Dans ton reverse proxy (Pangolin, Traefik, Nginx), pointe `statut.example.org` vers `loupe:8080` **sans SSO**.
3. Loupe sert automatiquement la page publique sur `/` et renvoie **`404 Not Found`** sur `/admin`, `/api/etat`, `/api/flux`, `/api/incidents` et `/api/agent/push`.
4. Dans `/admin`, coche/décoche les blocs visibles (bandeau global, maintenance, disponibilité %, historique, latence, thème) et bascule chaque sonde en **Public / Privé** en un clic.

---

## 4. Surveiller des machines distantes (Mode Agent Push)

Le mode agent utilise **le même binaire et la même image Docker** (`--agent`). L'agent n'ouvre **aucun port entrant** : il pousse ses métriques en HTTPS vers `POST /api/agent/push`.

### Prérequis si Loupe est derrière un SSO (ex. Pangolin)

Ajoute une règle `allow` (`match: path`) sur `/api/agent/push`. Chaque agent signe ses requêtes en **HMAC-SHA256** (`X-Agent-Id`, `X-Agent-Timestamp`, `X-Agent-Signature`) avec une fenêtre anti-rejeu de ±5 min *(le mode `Bearer` reste toléré pour la rétrocompatibilité des agents `0.7.x`)*.

### Déploiement en 1 clic depuis `/admin`

1. Clique sur **+ Nouvel agent** dans `/admin`.
2. Saisis le nom de la machine (`AGENT_ID` et `AGENT_SECRET` sont générés automatiquement).
3. Clique sur **Enregistrer & Déployer**.
4. Choisis l'onglet adapté à la machine cible :
   - **Docker Compose** : idéal pour un NAS (UGREEN, Synology) ou un serveur Docker. *(Astuce NAS : remplace `/:/host/rootfs:ro` par `/volume1:/host/rootfs:ro` pour mesurer l'espace du volume de données.)*
   - **Service `systemd`** (`amd64` ou `arm64`) : idéal pour un Raspberry Pi ou un VPS sans Docker. Le script télécharge le binaire statique depuis les GitHub Releases et crée un service non privilégié (`loupe-agent`).

Dans `/admin`, un badge affiche la version de chaque agent connecté et signale automatiquement si une mise à jour est disponible par rapport au serveur.

---

## 5. Sauvegarde, incidents & maintenance

- **Sauvegarde à chaud (`.tar.gz`)** : clique sur **Sauvegarde** dans `/admin` (`GET /api/admin/backup`) pour télécharger une archive contenant `loupe.yml` et un snapshot SQLite cohérent (`VACUUM INTO`).
- **Journal des incidents** : déplie **Journal des incidents** en bas du tableau de bord `/` (ou interroge `GET /api/incidents`) pour consulter l'historique des dégradations et coupures avec leur durée.
- **Fenêtres de maintenance** : activables manuellement (avec durée) ou planifiées par jour/horaire et par groupe depuis `/admin` (les relevés continuent, les alertes sont mises en silence).
- **Mise à jour du serveur et des agents Docker** :
  ```bash
  docker compose pull && docker compose up -d && docker image prune -f
  ```
- **Mise à jour des agents `systemd` (`amd64` / `arm64`)** :
  ```bash
  ARCH=$(case "$(uname -m)" in x86_64) echo amd64;; aarch64|arm64) echo arm64;; *) exit 1;; esac) &&   curl -fsSL "https://github.com/boris22100/loupe/releases/latest/download/loupe-linux-${ARCH}" -o /tmp/loupe-new &&   chmod +x /tmp/loupe-new && sudo mv /tmp/loupe-new /usr/local/bin/loupe && sudo systemctl restart loupe-agent
  ```
- **Documentation & audits** : consulte [README.md](https://github.com/boris22100/loupe/blob/main/README.md), [SECURITY.md](https://github.com/boris22100/loupe/blob/main/SECURITY.md), [ACCESSIBILITY.md](https://github.com/boris22100/loupe/blob/main/ACCESSIBILITY.md) et [CHANGELOG.md](https://github.com/boris22100/loupe/blob/main/CHANGELOG.md).
