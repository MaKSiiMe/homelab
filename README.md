# homelab

Infrastructure du serveur `s56c-srv` (Debian 13, Docker + Portainer CE), gérée en GitOps : chaque dossier est une stack Git Portainer qui suit la branche `main` (polling 5 min).

| Dossier | Stack | Contenu |
|---|---|---|
| `monitoring/` | `monitoring` | Uptime Kuma, Dozzle, socket-proxy Docker en lecture seule |
| `metrics/` | `metrics` | Prometheus, Alertmanager, Grafana, node_exporter, cAdvisor, smartctl_exporter |
| `satisfactory/` | `satisfactory` | Calculateur d'usines Satisfactory (image ghcr, code dans `MaKSiiMe/satisfactory-calc`), accès par clé via Tailscale Funnel :8443 |
| `sn44/` | `sn44` | Collecteur de données du minage Bittensor SN44 (image `ghcr.io/maksiime/sn44-collector`, code dans `MaKSiiMe/sn44-miner`) |
| `minecraft/` | `minecraft` | Serveur Paper de VoxelPlace mis en veille par mc-router (arrêt après 10 min sans joueur, démarrage à la connexion), socket-proxy dédié |
| `mlflow/` | `mlflow` | Serveur MLflow (suivi des expériences ML, artefacts servis par HTTP), `http://100.124.153.20:5050` par Tailscale, et sa sauvegarde quotidienne `mlflow-backup` |

Les secrets ne sont jamais dans ce dépôt : ce sont des variables de la stack dans Portainer.

## Qui surveille quoi

| Question | Outil | Alerte |
|---|---|---|
| Le conteneur / le service répond-il ? | Uptime Kuma | Discord `#alertes` |
| Les ressources tiennent-elles (RAM, disque, CPU, température, SSD) ? | Prometheus → Alertmanager | Discord `#alertes` |
| Kuma est-il vivant ? | cron → healthchecks.io | Discord (healthchecks.io) |
| Prometheus et Alertmanager sont-ils vivants ? | alerte `Watchdog` → healthchecks.io | Discord (healthchecks.io) |
| La sauvegarde MLflow a-t-elle moins de 26 h ? | Uptime Kuma (sonde Docker sur `mlflow-backup`, `unhealthy` sinon) | Discord `#alertes` |
| Le collecteur SN44 tourne-t-il, Score a-t-il changé son manifest ? | Prometheus (job `sn44`, label `projet=sn44`) → Alertmanager | Discord `#sn44` |

## Limites mémoire : pas de swap

Tout service avec un `mem_limit` doit avoir un `memswap_limit` **égal** (la CI le vérifie). Sans `memswap_limit`, Docker autorise un swap égal à la limite (`memswap_limit` = 2 × `mem_limit`), et ce swap est sur le SSD. Un conteneur trop serré n'est alors pas tué : il swappe et relit son cache en boucle, ce qui use le disque sans qu'on le voie. Exemple : grafana le 18/11, avec une limite de 256m, avait ~124 Mo en swap, et avait lu 91 Go et écrit 39 Go en 17 h, sans aucun utilisateur. Sans swap, la limite est atteinte franchement : OOM kill, signalé par l'alerte `ConteneurOomKill`, et on augmente `mem_limit`.

## Stack `metrics` : règles d'édition

Portainer CE ne monte pas les fichiers du dépôt (chemins relatifs réservés à la Business Edition). Les configurations sont donc écrites en ligne dans `metrics/compose.yml` (`configs: content`) et copiées dans les conteneurs à leur création.

1. **`$$` au lieu de `$`** dans les blocs `content` : Compose interpole les variables (`{{ $$labels.job }}`, `{{ $$value }}`).
2. **Incrémenter `homelab.config-rev`** après toute modification d'une config : Compose ne recrée pas un conteneur quand seul le contenu d'une config change.
3. La CI (`.github/workflows/validate.yml`) rend le compose et passe les configs à `promtool` et `amtool`. Ne pas fusionner si elle est rouge : Portainer déploierait la config cassée.

**Variables Portainer de la stack `metrics`** : `DISCORD_WEBHOOK_URL`, `HEALTHCHECKS_WATCHDOG_URL`, `GRAFANA_ADMIN_PASSWORD`, `SN44_DISCORD_WEBHOOK_URL` (webhook du canal `#sn44`) (ce dernier n'est lu qu'à la création de la base Grafana). Elles sont injectées par interpolation (`${VAR:?}`) dans des configs montées sous `/run/secrets/` : `secrets: environment:` ne reçoit pas les variables Portainer. Après avoir changé l'une d'elles, incrémenter `homelab.config-rev`.

**Prérequis sur l'hôte**
- `net.ipv4.ip_nonlocal_bind = 1` (déjà en place pour la stack `monitoring`).
- node_exporter tourne dans le réseau de l'hôte et écoute sur `10.203.0.1:9100`, la passerelle du pont `br-metrics`. UFW doit laisser passer Prometheus :
  ```bash
  sudo ufw allow in on br-metrics to 10.203.0.1 port 9100 proto tcp comment 'Prometheus -> node_exporter'
  ```
- La stack `monitoring` doit tourner (cAdvisor passe par son socket-proxy, réseau `monitoring_socket`).
- cAdvisor monte `/run/containerd/containerd.sock` : Docker utilise le stockage d'images de containerd, et sans ce socket cAdvisor ne nomme aucun conteneur. Ce socket équivaut à un accès root ; compromis accepté (aucun port publié, image épinglée).

**Tableaux de bord Grafana** : provisionnés depuis ce dépôt (configs `grafana_dashboard_*`, dossier `SN44`), en lecture seule dans l'interface. Pour les modifier, passer par une PR.

**Accès (Tailscale uniquement)** : Grafana `:3000`, Prometheus `:9090`, Alertmanager `:9093` sur `100.124.153.20`.

## Stack `sn44`

Collecteur 24/7 des données publiques de Score pour le minage du subnet 44 : il n'a ni clé ni secret, ne publie aucun port, et rejoint le réseau `metrics` pour être scrapé (job `sn44`). Ses données (shards, réponses, images, ~80 Mo/jour, ~7 Go de rattrapage initial) sont dans le volume `sn44_data`.

Déployer une nouvelle version du collecteur : changer le tag `sha-…` de l'image dans `sn44/compose.yml` par PR. Les alertes portant `projet="sn44"` partent sur le webhook `SN44_DISCORD_WEBHOOK_URL` (route dédiée dans Alertmanager).

**MLflow** : voir la stack `mlflow`, à la même adresse (`http://100.124.153.20:5050`).

## Stack `mlflow`

Suivi des expériences ML : entraînements SN44 lancés sur le Legion, essais depuis le WSL. Adresse `http://100.124.153.20:5050`, par Tailscale uniquement, sans authentification. Une seule instance (1 worker), métadonnées en SQLite et artefacts dans le volume externe `mlflow_data`. Les clients envoient et lisent leurs artefacts par HTTP (`--serve-artifacts`), sans partage de fichiers. Avant le 07/12, c'était le service `sn44-mlflow` de la stack `sn44`, sur le même port ; ses données ont été copiées depuis le volume `sn44_sn44_mlflow`.

- **Sécurité** :
  - `--allowed-hosts=100.124.153.20:5050,localhost:5050` : seul l'accès Tailscale et le healthcheck local sont acceptés. Tout autre en-tête `Host` est refusé, ce qui protège du DNS rebinding.
  - `--cors-allowed-origins=http://100.124.153.20:5050` : nécessaire aux POST de l'interface web.
  - Jamais de `*`, ni de `--disable-security-middleware`.
  - Si l'adresse change (nom MagicDNS par exemple), mettre à jour les deux listes.
- **Healthcheck** : `/health`, interrogé en Python parce que l'image n'a ni curl ni wget. Kuma surveille la même URL.
- **Pas de métriques Prometheus** : `--expose-prometheus` exige `prometheus_flask_exporter`, absent de l'image officielle, et le serveur ne démarrerait pas. Il faudrait une image maison. cAdvisor suit la mémoire et le CPU du conteneur.
- **Job runner désactivé** (`MLFLOW_SERVER_ENABLE_JOB_EXECUTION=false`) : il ajoutait environ 2,3 Go de RAM pour des fonctions GenAI inutiles ici.
- **Mettre à jour MLflow** : changer le tag de l'image par PR, et mettre le client à la même version.

### Sauvegarde : `mlflow-backup`

- **Quoi** : chaque jour à 02:45 UTC, une archive `~/backups/mlflow/mlflow-AAAA-MM-JJ-HHMM.tgz` (mode 600) qui contient `mlflow.db` et `artifacts/`. Les 7 dernières sont gardées, environ 510 Mio chacune le 07/12. `~/backups` est sur le disque système, pas sur celui des volumes Docker.
- **Comment** :
  - La base est copiée par l'API backup de SQLite en une seule étape. La copie est cohérente même si le serveur écrit pendant ce temps, et un `integrity_check` la vérifie avant l'archivage.
  - L'archive est relue entièrement (CRC gzip, puis liste des membres) avant d'être renommée de `.part` en `.tgz`.
  - Les restes d'une sauvegarde interrompue (`*.part`) sont supprimés au démarrage.
  - Une sauvegarde manquée (conteneur arrêté au moment prévu) est faite au démarrage. Après un échec, nouvel essai toutes les 15 min.
- **Droits** : même image que le serveur, utilisateur 1000 (propriétaire de `~/backups`), volume monté en lecture seule. Le dossier `~/backups/mlflow` doit exister (`mkdir -m 700`) : Docker ne le crée pas (`create_host_path: false`).
- **Surveillance** : le healthcheck passe `unhealthy` si la dernière archive a plus de 26 h. La sonde Docker de Kuma sur `mlflow-backup` le signale. Les journaux sont dans Dozzle (`OK …` ou `ÉCHEC …`).
- **Restaurer** (exemple avec la dernière archive) :

  ```bash
  docker stop mlflow
  A=$(ls ~/backups/mlflow/mlflow-*.tgz | tail -1)
  docker run --rm -v mlflow_data:/mlflow -v "$A":/a.tgz:ro alpine:3.22 \
    sh -c 'rm -rf /mlflow/mlflow.db /mlflow/artifacts && tar xzf /a.tgz -C /mlflow'
  docker start mlflow
  ```

  Les runs créés après l'archive sont perdus. Pour ne récupérer qu'un fichier, `tar xzf <archive> artifacts/<exp>/<run>/…` dans un dossier temporaire suffit.

**Exemple depuis le WSL** (Tailscale actif sous Windows), dans un venv :

```bash
python3 -m venv ~/.venvs/mlflow && . ~/.venvs/mlflow/bin/activate
pip install "mlflow==3.18.0"          # même version que le serveur
export MLFLOW_TRACKING_URI=http://100.124.153.20:5050
python - <<'PY'
import mlflow, pathlib
mlflow.set_experiment("test")
with mlflow.start_run(run_name="wsl-smoke"):
    mlflow.log_param("lr", 0.01)
    mlflow.log_metric("loss", 0.42)
    pathlib.Path("note.txt").write_text("artefact de test\n")
    mlflow.log_artifact("note.txt")   # envoyé au serveur par HTTP
PY
```

## Stack `satisfactory`

Site pour les 4 joueurs de la partie Satisfactory. Variable Portainer : `SATISFACTORY_CLE` (clé d'accès, 16 caractères minimum ; incrémenter `homelab.config-rev` après l'avoir changée). Publié sur Internet par Tailscale Funnel au port 8443 (`sudo tailscale funnel --bg --https=8443 http://127.0.0.1:8090`) ; le port 443 du Funnel est celui de VoxelPlace. Retirer : `sudo tailscale funnel --https=8443 off`.

## Stack `minecraft`

Serveur Paper du pont VoxelPlace (plugin relié à `voxelplace-api` sur le réseau `voxelplace_default`), joint par le tunnel playit : `playitd` (systemd, hôte) → `127.0.0.1:25565` → `mc-router` → `minecraft-paper:25565`. Paper ne publie aucun port. **Il n'est plus joignable par Tailscale sur `:25565`**, seulement par playit.

**Variable Portainer** : `MC_RCON_PASSWORD` (incrémenter `homelab.config-rev` de `paper` après l'avoir changée). Le monde est dans le volume externe `minecraft-server_mc_data`, créé par l'ancienne stack de l'éditeur web : supprimer la stack ne le supprime pas.

### Mise en veille (mc-router, vérifié dans le code v1.57.2)
- Routage : Paper porte `mc-router.host: mc-router` (le nom de la sonde Kuma) et `mc-router.default: true` (toute autre adresse, dont celle de playit). **`mc-router.host` est obligatoire** : sans lui, mc-router ignore le conteneur, même avec `default`.
- Arrêt (`docker stop`, 60 s pour sauvegarder le monde) **10 min après le départ du dernier joueur**. Le compte à rebours part aussi quand le serveur démarre sans joueur (démarrage de mc-router, redéploiement, reboot) : un serveur réveillé pour rien se rendort.
- **Démarrage à la connexion d'un joueur** (environ 1 min ; mesuré le 07/12 : 44 à 53 s entre le démarrage du conteneur et « Done »). Un client 1.13+ reste sur « Connexion… » jusqu'à 150 s puis entre directement ; sinon il est déconnecté avec « Démarrage du serveur (~1 min)… » et se reconnecte. Une fois entré, le plugin redessine encore la toile pendant environ 55 s (2048 lignes, 2 par tick).
- **Un simple ping de statut ne réveille pas** : la liste des serveurs du client ou la sonde Kuma voient « serveur en veille », puis « démarrage en cours » pendant le réveil. Ces pings ne repoussent pas non plus la mise en veille (`AUTO_SCALE_STATUS_RESETS_DOWN_TIMER` vaut `false` par défaut).
- `restart: unless-stopped` : un serveur endormi **reste endormi après un reboot**, alors que `always` le redémarrerait.
- **Redéploiement** : Portainer redéploie toutes les stacks Git à chaque nouveau commit de `main`, quel que soit le dossier modifié (`docker compose up -d`). **Vérifié le 07/12 (fusion de #19)** : chaque fusion dans `main` réveille Paper. Fusion à 17:10:47 UTC, Paper démarré à 17:10:57 alors qu'il était en veille, puis rendormi par mc-router au bout de 10 min sans joueur (arrêté vers 17:21). Coût : environ 10 min de Paper éveillé (~2,5 Go de RAM) par fusion. Autre constat : Portainer supprime les conteneurs orphelins (services retirés d'un compose) au redéploiement.
- Les commandes `RCON_CMDS_STARTUP` sont rejouées à chaque réveil. Elles ne font que remettre une valeur fixe, donc les rejouer est sans effet. Depuis 1.21.11, les règles s'appellent `advance_time` et `advance_weather`.

### Accès de mc-router à Docker : `mc-socket-proxy`
mc-router ne voit pas le socket Docker : il passe par un proxy dédié (`wollomatic/socket-proxy`) sur un réseau `internal`, qui n'accepte que lui (`SP_ALLOWFROM`) et filtre chaque méthode HTTP par une liste de chemins.

- **Ce que mc-router peut faire** : lister et **inspecter tous les conteneurs de l'hôte, variables d'environnement comprises** (donc les secrets passés en variables aux autres stacks), suivre les événements Docker, et **démarrer ou arrêter n'importe quel conteneur**. Le proxy filtre par chemin, pas par conteneur.
- **Ce qu'il ne peut pas faire** : créer, exécuter (`exec`), supprimer, tuer ou modifier un conteneur, ni toucher aux images, aux volumes ou aux réseaux.
- **Pourquoi pas le proxy Tecnativa**, celui de `monitoring` : ses options `ALLOW_START` et `ALLOW_STOP` exigent `POST=1`, et avec `CONTAINERS=1` (nécessaire pour lister les conteneurs), tout POST sous `/containers` passe, y compris `create` et `exec`. Cela revient à un accès root à l'hôte. Le proxy de `monitoring` reste en lecture seule et n'est pas partagé.
- `user: "65534:989"` : 989 est le GID du groupe `docker` de l'hôte (`getent group docker`). À mettre à jour s'il change.

### Mémoire
- `MEMORY: 2G` (tas Java fixe, `-Xms` = `-Xmx`) et `mem_limit: 3g`. Éveillé, le conteneur occupe environ 2,5 Go quelle que soit la charge : les options Aikar (`AlwaysPreTouch`) réservent tout le tas au démarrage, donc le RSS ne dit pas ce que le serveur utilise vraiment.
- Le moment le plus lourd est probablement le redessin du réveil : il parcourt les 2048 × 2048 blocs de la toile, soit environ 16 000 chunks chargés.
- **Mesure en cours** : le journal du GC (`JVM_OPTS`, `-Xlog:gc`) donne la taille du tas après chaque collecte. Ni `jcmd` (absent de l'image JRE) ni spark par RCON (réponse asynchrone perdue) ne permettent de la lire autrement. Après quelques parties :

  ```bash
  docker run --rm -v minecraft-server_mc_data:/d:ro alpine:3.22 sh -c 'cat /d/logs/gc.log*' | grep -o '[0-9]*M->[0-9]*M([0-9]*M)' | sort -t'>' -k2 -n | tail -5
  ```

  Le nombre après `->` est le tas occupé après une collecte. Si le maximum reste nettement sous 1 Go, `MEMORY: 1536M` et `mem_limit: 2g` (avec `memswap_limit`) sont envisageables.

### Supervision
- Kuma : une sonde GameDig Minecraft sur `mc-router:25565`, qui répond « en veille » sans réveiller le serveur, et deux sondes docker, `mc-router` et `mc-socket-proxy`.
- Pas de sonde docker sur `minecraft-paper` : il est arrêté pendant la veille.

### Limites connues
- **Pixel posé en jeu pendant le redessin qui suit un réveil.** Au réveil, le plugin recharge toute la fenêtre de la toile depuis l'API (`requestGridRefresh()`) : les pixels posés sur le site pendant la veille apparaissent bien en jeu. Mais un pixel posé en jeu pendant ce redessin peut être écrasé visuellement par l'instantané. Il reste bien enregistré côté site ; seul l'affichage en jeu est faux jusqu'à sa prochaine mise à jour. **Correctif : VoxelPlace PR #23** (le redessin saute les pixels reçus pendant le rechargement), effectif une fois le plugin reconstruit et installé.
