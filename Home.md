# Bienvenue sur le Wiki de Loupe

**Loupe** est un outil de surveillance d'infrastructure auto-hébergé, léger (Go + SQLite, image Docker `FROM scratch`, frontend `< 150 Ko` sans CDN), conforme **WCAG 2.1 AA** et pensé pour fonctionner aussi bien en local qu'en multi-nœuds via des **agents Push**.

---

## 1. Installation du serveur Loupe (Docker Compose)

Crée un répertoire dédié et prépare les fichiers de base :

```bash
mkdir -p ~/loupe/{config,data} && cd ~/loupe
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

Démarre le service :

```bash
docker compose up -d
curl -s http://127.0.0.1:8070/sante
```

---

## 2. Configurer ses sondes dans `/admin`

1. Ouvre `[https://loupe.example.org/admin](https://loupe.example.org/admin)` et connecte-toi avec `LOUPE_ADMIN_PASS`.
2. Crée tes groupes (`INFRASTRUCTURE`, `SERVICES WEB`, `RÉSEAU & DNS`, etc.) et ajoute tes sondes (HTTP/HTTPS, TCP, ICMP, DNS, Certificat TLS, Docker, Système, Températures, Pangolin, Agent Push).
3. Clique sur **Enregistrer et appliquer** : la configuration est écrite de façon atomique dans `config/loupe.yml` et rechargée à chaud sans redémarrer le conteneur.

---

## 3. Exposer une page de statut publique dédiée (`LOUPE_STATUT_HOST`)

Pour remplacer une page de statut publique directement à la racine d'un domaine (ex. `[https://statut.example.org/](https://statut.example.org/)`) :

1. Définis `LOUPE_STATUT_HOST=statut.example.org` dans `.env` et recrée le conteneur (`docker compose up -d --force-recreate`).
2. Dans ton reverse proxy (Pangolin, Traefik, Nginx), pointe `statut.example.org` vers `loupe:8080` **sans SSO**.
3. Loupe sert automatiquement la page publique sur `/` et renvoie **`404 Not Found`** sur `/admin`, `/api/etat`, `/api/flux` et `/api/agent/push`.
4. Dans `/admin`, coche/décoche les blocs visibles (bandeau global, maintenance, disponibilité %, historique, latence, thème) et bascule chaque sonde en **Public / Privé** en un clic.

---

## 4. Surveiller des machines distantes (Mode Agent Push)

Le mode agent utilise **le même binaire et la même image Docker** (`--agent`). L'agent n'ouvre **aucun port entrant** : il pousse ses métriques en HTTPS vers `POST /api/agent/push`.

### Prérequis si Loupe est derrière un SSO (ex. Pangolin)

Ajoute une règle `allow` (`match: path`) sur `/api/agent/push`. La route reste protégée par le couple `AGENT_ID` + `AGENT_SECRET` (comparaison SHA-256 en temps constant).

### Déploiement en 1 clic depuis `/admin`

1. Clique sur **+ Nouvel agent** dans `/admin`.
2. Saisis le nom de la machine (l'`AGENT_ID` et l'`AGENT_SECRET` sont générés automatiquement).
3. Clique sur **Enregistrer & Déployer**.
4. Choisis l'onglet adapté à la machine cible :
   * **Docker Compose** : idéal pour un NAS (UGREEN, Synology) ou un serveur Docker. *(Astuce NAS : remplace `/:/host/rootfs:ro` par `/volume1:/host/rootfs:ro` pour mesurer l'espace du volume de données.)*
   * **Service `systemd`** (`amd64` ou `arm64`) : idéal pour un Raspberry Pi ou un VPS sans Docker. Le script télécharge le binaire statique depuis les GitHub Releases et crée un service non privilégié (`loupe-agent`).

---

## 5. Sécurité et maintenance

* **Fenêtres de maintenance** : activables manuellement (avec durée) ou planifiées par jour/horaire et par groupe depuis `/admin`.
* **Mises à jour** : `docker compose pull && docker compose up -d`.
* **Audit** : consulte [SECURITY.md](https://github.com/boris22100/loupe/blob/main/SECURITY.md) et [ACCESSIBILITY.md](https://github.com/boris22100/loupe/blob/main/ACCESSIBILITY.md).
