# homelab

Infrastructure du serveur `s56c-srv` (Debian 13, Docker + Portainer CE), gérée en GitOps : chaque dossier est une stack Git Portainer qui suit la branche `main` (polling 5 min).

| Dossier | Stack | Contenu |
|---|---|---|
| `monitoring/` | `monitoring` | Uptime Kuma, Dozzle, socket-proxy Docker en lecture seule |
| `metrics/` | `metrics` | Prometheus, Alertmanager, Grafana, node_exporter, cAdvisor, smartctl_exporter, json_exporter |
| `satisfactory/` | `satisfactory` | Calculateur d'usines Satisfactory (image ghcr, code dans `MaKSiiMe/satisfactory-calc`), accès par clé via Tailscale Funnel :8443 |
| `sn44/` | `sn44` | Collecteur de données du minage Bittensor SN44 (image `ghcr.io/maksiime/sn44-collector`, code dans `MaKSiiMe/sn44-miner`) |
| `minecraft/` | `minecraft` | Serveur Paper de VoxelPlace mis en veille par mc-router (arrêt après 10 min sans joueur, démarrage à la connexion), socket-proxy dédié |
| `logs/` | `logs` | Loki et Alloy : logs des conteneurs et de journald dans Grafana (Explore, source « Loki »), 7 jours |
| `glance/` | `glance` | Page d'accueil : santé de l'hôte, alertes, services, serveurs de jeu, veille (dont GitHub Trending), SN44, `http://100.124.153.20:8082` |
| `changedetection/` | `changedetection` | changedetection.io : offres d'emploi ML (API Greenhouse, Lever, Ashby) et autres pages, `http://100.124.153.20:8083` |
| `mlflow/` | `mlflow` | Serveur MLflow (suivi des expériences ML, artefacts servis par HTTP), `http://100.124.153.20:5050` par Tailscale, et sa sauvegarde quotidienne `mlflow-backup` |
| `backrest/` | `backrest` | Backrest (interface de restic) : sauvegarde quotidienne des volumes sans copie ailleurs vers `~/backups/restic`, `http://100.124.153.20:9898` par Tailscale |
| `jellyfin/` | `jellyfin` | Jellyfin : films et séries, `http://100.124.153.20:8096` par Tailscale |
| `agent/` | `agent` | Agent Claude Code sur Discord (salon dédié) : lit Prometheus et Loki, diagnostique, ne modifie rien |

Les secrets ne sont jamais dans ce dépôt : ce sont des variables de la stack dans Portainer.

## Qui surveille quoi

| Question | Outil | Alerte |
|---|---|---|
| Le conteneur / le service répond-il ? | Uptime Kuma | Discord `#monitoring` |
| Les ressources tiennent-elles (RAM, disque, CPU, température, SSD) ? | Prometheus → Alertmanager | Discord `#monitoring` |
| Que disaient les logs (conteneurs, journald), jusqu'à 7 jours en arrière ? | Grafana Explore, source « Loki » (stack `logs`). En direct, conteneur par conteneur : Dozzle | aucune |
| Kuma est-il vivant ? | cron → healthchecks.io | Discord `#monitoring` (via healthchecks.io) |
| Prometheus et Alertmanager sont-ils vivants ? | alerte `Watchdog` → healthchecks.io | Discord `#monitoring` (via healthchecks.io) |
| La sauvegarde MLflow a-t-elle moins de 26 h ? | Uptime Kuma (sonde Docker sur `mlflow-backup`, `unhealthy` sinon) | Discord `#monitoring` |
| Les sauvegardes restic (Backrest) ont-elles réussi ? | Backrest (crochet « en cas d'erreur » de chaque plan) ; Kuma (sonde Docker sur `backrest`) pour l'interface | Discord `#monitoring` |
| Le collecteur SN44 tourne-t-il, Score a-t-il changé son manifest ? | Prometheus (job `sn44`, label `projet=sn44`) → Alertmanager | Discord `#sn44` |

## Limites mémoire : pas de swap

Tout service avec un `mem_limit` doit avoir un `memswap_limit` **égal** (la CI le vérifie). Sans `memswap_limit`, Docker autorise un swap égal à la limite (`memswap_limit` = 2 × `mem_limit`), et ce swap est sur le SSD. Un conteneur trop serré n'est alors pas tué : il swappe et relit son cache en boucle, ce qui use le disque sans qu'on le voie. Exemple : grafana le 18/11, avec une limite de 256m, avait ~124 Mo en swap, et avait lu 91 Go et écrit 39 Go en 17 h, sans aucun utilisateur. Sans swap, la limite est atteinte franchement : OOM kill, signalé par l'alerte `ConteneurOomKill`, et on augmente `mem_limit`.

## Mises à jour des images : Renovate

`renovate.json` : Renovate lit les `compose.yml` (et les actions de `.github/workflows/`) et ouvre une PR par image à mettre à jour.

- **Quand** : le lundi entre 00:00 et 06:59 (heure de Paris), 5 PR ouvertes au plus à la fois.
- **Jamais de fusion automatique** : fusionner = déployer (Portainer suit `main`). Chaque PR se relit et se fusionne à la main, comme les autres.
- **Montées majeures** : aucune PR tant qu'elles ne sont pas cochées dans l'issue « Dependency Dashboard » du dépôt (changelog à lire d'abord).
- **Images exclues** : `ghcr.io/maksiime/*` (satisfactory, sn44…), dont le tag `sha-…` est changé par la PR que prépare la CI de chaque app.
- **Tags flottants** (`louislam/uptime-kuma:2`, `tecnativa/docker-socket-proxy:latest`) : Renovate ne propose rien tant qu'ils ne sont pas épinglés sur une version.
- **Activation** (une fois) : installer l'app GitHub [Mend Renovate](https://github.com/apps/renovate) sur le seul dépôt `MaKSiiMe/homelab`. Elle ouvre d'abord une PR « Configure Renovate » : la fermer, la config est déjà là.
- **Après une PR Renovate** : aucune `homelab.config-rev` à incrémenter, le changement d'image suffit à recréer le conteneur.

## Stack `agent` : mise en service

L'agent n'a ni terminal, ni fichiers, ni web, ni socket Docker, ni jeton GitHub : seulement trois lectures (`alertes`, `prometheus`, `loki`) et le bot Discord. Il répond à la demande ; les alertes restent celles d'Alertmanager et de Kuma. Son usage compte dans les limites de l'abonnement Claude.

1. **Bot** : [Discord Developer Portal](https://discord.com/developers/applications) > *New Application* > *Bot*. Couper *Public Bot*, activer *Message Content Intent*, copier le jeton. Dans *OAuth2 > URL Generator*, cocher `bot` et l'inviter sur un serveur privé.
2. **Identifiant** : Discord, *Paramètres > Avancés > Mode développeur*, puis clic droit sur **son propre compte** (pas sur le bot) > *Copier l'identifiant de l'utilisateur*.
3. **Portainer** : *Add stack > Repository*, `agent/compose.yml`, variables `AGENT_DISCORD_BOT_TOKEN`, `AGENT_DISCORD_USER_ID` et `AGENT_DISCORD_CHANNEL_ID` (clic droit sur le salon > *Copier l'identifiant du salon*). Le bot doit pouvoir y voir le salon, écrire et lire l'historique.
4. **Connexion**, une fois : `ssh -t s56c docker attach agent`. Choisir le thème, se connecter au compte Claude avec le lien affiché, accepter le dossier. Quitter avec **Ctrl+P puis Ctrl+Q** (Ctrl+C arrêterait l'agent).
5. **Essai** : écrire dans le salon, sans mention, « combien de RAM libre ? ». Le message privé marche aussi.

- La connexion Claude est dans le volume `agent_home` : ne pas le sauvegarder ailleurs. Pour la couper : supprimer la stack et le volume, puis déconnecter la session dans les réglages du compte Claude.
- Le conteneur a accès à Internet et, comme tout conteneur, aux ports ouverts de l'hôte. C'est l'absence d'outils qui le limite, pas le réseau.
- L'extension Discord est en préversion et n'est pas figée sur une version.
- Le bot ne répond pas : vérifier que *Message Content Intent* est enregistré, que le bot est sur un serveur commun, et que l'identifiant est celui d'un compte humain. Sans l'intent, l'extension Discord s'arrête aussitôt et la sonde passe à `unhealthy`.
- Après un changement de jeton ou de consignes, incrémenter `homelab.config-rev`.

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

**Nouveaux dépôts de Score** : `json-exporter` (stack `metrics`) lit toutes les 4 min la liste des dépôts publics de `score-technologies` ; `SN44NouveauDepot` prévient sur `#sn44` quand un dépôt apparaît (BotBench peut sortir sans passer par le manifest). Ne voit ni un nouveau dossier dans un dépôt existant, ni une autre organisation.

**MLflow** : voir la stack `mlflow`, à la même adresse (`http://100.124.153.20:5050`).

## Stack `logs`

Logs de tous les conteneurs et du journal de l'hôte (journald), interrogeables dans **Grafana → Explore → source « Loki »**, 7 jours d'historique. Dozzle reste l'outil du direct.

```
conteneurs --(API Docker, socket-proxy en lecture seule)--> alloy --> loki <-- grafana
journald (/var/log/journal, lecture seule) ----------------> alloy
```

- **Images** : `grafana/loki:3.7.11` et `grafana/alloy:v1.22.0`, épinglées, mises à jour par PR. La CI vérifie les configs avec ces mêmes images (`loki -verify-config`, `alloy validate`).
- **Aucun port publié** : Grafana et Prometheus joignent `loki:3100` et `alloy:12345` par le réseau `metrics`.
- **Pas de `read_only`** : Compose copie les configs en ligne (`configs: content`) dans le conteneur à sa création, et refuse de le faire pour un service en lecture seule (`cannot create config … in read-only service`). `docker compose config` et la CI ne le voient pas, l'erreur n'apparaît qu'au `up`.
- **Supervision** : pas de healthcheck Docker. L'image Loki est distroless depuis la 3.6 (ni sh ni wget), et Alloy n'en a pas besoin. Prometheus scrape les deux (jobs `loki` et `alloy`), donc `CibleInjoignable` alerte s'ils tombent ; Kuma a deux sondes Docker. **Créer la stack `logs` juste après une fusion qui ajoute ces jobs**, sinon l'alerte se déclenche. Pour vérifier `/ready` à la main : `docker run --rm --network metrics alpine:3.22 wget -qO- http://loki:3100/ready`.
- **Accès à Docker** : Alloy passe par le `socket-proxy` de `monitoring`, en lecture seule (`POST=0`).
  - `loki.source.docker` utilise `ContainerInspect`, `ContainerLogs` et `Info`, déjà couverts par `CONTAINERS=1` et `INFO=1`.
  - `discovery.docker` (code de découverte de Prometheus) appelle aussi `GET /networks`, et échoue entièrement si l'appel est refusé. D'où **`NETWORKS=1`**, ajouté pour lui le 08/12 : la liste des réseaux (noms, sous-réseaux, labels) devient lisible par tous les clients du proxy.
  - Comme Kuma, Dozzle et cAdvisor, Alloy peut inspecter les conteneurs, variables d'environnement comprises.
- **journald** : Alloy tourne sous l'utilisateur `473` de l'image (pas root), avec le groupe `systemd-journal` de l'hôte (`999` ; à mettre à jour s'il change). `/var/log/journal`, `/run/log/journal` et `/etc/machine-id` sont montés en lecture seule. Au premier démarrage, il ne remonte pas au-delà de 12 h (`max_age`).
- **Labels : `container`, `stack`, `level`, rien d'autre.**
  - journald a `stack="hote"`, et ses lignes sont réécrites en `identifiant: message`.
  - `level` vaut `debug`, `info`, `warn` ou `error`. Pour un conteneur, c'est le premier mot de niveau trouvé dans la ligne (logfmt `level=`, tracing, `[WARN]`…), après suppression des codes couleur ANSI. Sans mot reconnu, pas de label. Pour journald, il vient de `PRIORITY`.
  - Loki ne déduit ni `service_name` ni `detected_level` (`discover_service_name: []`, `discover_log_levels: false`), et ne découpe pas les flux (`shard_streams` désactivé, sinon un label `__stream_shard__` apparaît).
- **socket-proxy** : ses requêtes en 200 (environ 59 000 lignes par jour) sont écartées. Les autres codes restent : un 403 signale un appel d'API refusé.
- **Secrets** : aucun dans les logs au 08/12 (recherche par motifs, résultats seulement comptés). En défense, Alloy remplace par `***` ce qui suit les webhooks Discord, `/api/push/` (Kuma), `hc-ping.com/`, `Bearer`, `token=`, `key=`, `apikey=`, `password=` et `secret=`, pour toutes les sources. Vérification : `{stack=~".+"} |~ "webhooks/|api/push/|hc-ping.com/"` ne doit montrer que des `***`.
- **Rétention de 7 jours, réellement appliquée** :
  - `retention_period: 168h`, appliquée par le compactor (`retention_enabled: true`, passe toutes les 10 min, suppression effective 2 h après le marquage). Sans compactor, Loki n'efface rien.
  - Les lignes de plus de 7 jours sont refusées par Loki à l'ingestion (400 `timestamp too old`). Alloy relit l'historique json-file d'un conteneur au démarrage et à chaque reconnexion de son flux, ce qui arrive au plus toutes les 10 min (timeout du socket-proxy, `could not transfer logs … unexpected EOF` dans les logs d'Alloy, sans conséquence). Avant le 08/12, il renvoyait donc en boucle les vieilles lignes de `pitwall`, `node-exporter` et `voxelplace-web` (171 lots refusés en 12 h). Alloy les jette désormais lui-même (`stage.drop` `older_than = "167h"`, compteur `loki_process_dropped_lines_total{reason="older_than_retention"}`). Un conteneur muet depuis plus de 7 jours, comme `pitwall` au 08/12, n'apparaît donc pas dans Loki.
  - Limites connues (comparaison `docker logs` / Loki du 08/12) : à la reconnexion, Alloy reprend à la seconde près, d'où quelques doublons possibles (une vingtaine sur 10 h pour `wikimastered`) ; et des lignes de `portainer` et `mc-router` lues par Alloy ne sont pas arrivées dans Loki, cause en cours de recherche. Pour un incident précis, `docker logs` reste la référence.
  - Pour le vérifier : métrique `loki_compactor_apply_retention_last_successful_run_timestamp_seconds` dans Prometheus.
- **Mémoire** : départ à 384m pour Loki (`GOMEMLIMIT=300MiB`, Loki ne lit pas la limite du cgroup ; caches intégrés à 32 Mo) et 256m pour Alloy (qui règle seul son `GOMEMLIMIT`). Valeurs finales à fixer après mesure. Au test du 08/12 : environ 95 Mio pour Loki, 78 Mio pour Alloy.

**Requêtes LogQL d'exemple** (Explore, source Loki) :

```logql
# 1. PitWall : erreurs de l'API Nadeo (niveau WARN dans PitWall), puis leur fréquence par heure
{container="pitwall", level=~"warn|error"} |= "Nadeo API"
sum by (level) (count_over_time({container="pitwall"} |= "Nadeo API" [1h]))

# 2. Erreurs par conteneur sur l'heure écoulée
sum by (container) (count_over_time({level="error"}[1h]))

# 3. Hôte (journald) : connexions SSH refusées
{stack="hote"} |= "sshd" |~ "Failed|Invalid user"
```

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

## Stack `backrest`

Backrest est une interface web pour [restic](https://restic.net) : sauvegardes planifiées, rétention, vérification du dépôt, navigation dans les instantanés et restauration. Adresse `http://100.124.153.20:9898`, par Tailscale uniquement, avec le compte Backrest créé à la première visite.

- **Ce qui est sauvegardé** : les volumes montés en lecture seule sous `/sources` (liste et raisons des exclusions en tête de `backrest/compose.yml`) : Minecraft, Portainer, Kuma, Grafana, les cartes Trackmania et la base PitWall, changedetection, satisfactory. Environ 1,7 Go au 09/12, dédupliqué par restic.
- **Pas sauvegardé ici** : la base VoxelPlace (copier les fichiers d'un PostgreSQL vivant ne suffit pas : il faut un `pg_dump`, à faire), MLflow (`mlflow-backup`), les données volumineuses ou régénérables (SN44, Prometheus, Loki, Redis de VoxelPlace).
- **Où** : dépôt restic dans `~/backups/restic` (disque système sdb ; les volumes Docker sont sur sda). Une panne d'un disque ne perd donc pas les deux copies, mais tout reste sur la même machine : une copie hors site (restic vers un stockage distant) est une étape suivante.
- **Droits** : Backrest tourne en root dans le conteneur, seul moyen de lire les volumes des autres stacks (propriétaires variés). Les fichiers du dépôt appartiennent donc à root : les supprimer à la main demande `sudo`. Passer par Backrest (forget/prune) pour le ménage.
- **Configuration** : dépôts, plans, rétention et alertes se règlent dans l'interface et sont stockés dans le volume `backrest_config` (`config.json`), pas dans ce dépôt. **Le mot de passe du dépôt restic est indispensable pour relire les sauvegardes** : le garder dans un gestionnaire de mots de passe, hors du serveur.

### Mise en route (une fois)

1. Avant la fusion, sur s56c : `mkdir -m 700 ~/backups/restic` (Docker ne crée pas le dossier : `create_host_path: false`).
2. Portainer : créer la stack Git `backrest` (dépôt `MaKSiiMe/homelab`, `main`, `backrest/compose.yml`, GitOps polling 5 min), sans variable.
3. Première visite de `http://100.124.153.20:9898` : identifiant d'instance `s56c-srv`, puis créer l'utilisateur.
4. **Repository** « s56c » : URI `/repos/s56c`, mot de passe généré et rangé hors du serveur ; *Prune* hebdomadaire, *Check* hebdomadaire.
5. **Plan** « volumes » : dépôt s56c, chemin `/sources`, planification quotidienne à 03:30 (Europe/Paris : après mlflow-backup 02:45 UTC), rétention 7 quotidiennes + 4 hebdomadaires.
6. **Crochets** du plan : sur *Snapshot Error* et *Any Error*, une notification Discord vers la webhook de `#monitoring`.
7. Lancer le plan une première fois (*Backup Now*), puis vérifier dans l'interface que l'instantané contient bien `/sources/minecraft` et les autres dossiers.
8. Kuma : sonde Docker sur le conteneur `backrest`.

### Restaurer

Dans l'interface : *Snapshots* → l'instantané → *Restore* vers `/data/restore` (ou télécharger un fichier). Pour remettre un volume en place, arrêter le conteneur concerné, puis copier depuis l'instantané restauré, par exemple pour Kuma :

```bash
docker stop uptime-kuma
docker run --rm -v backrest_data:/data:ro -v monitoring_kuma_data:/dest alpine:3.22 \
  sh -c 'cp -a /data/restore/<chemin>/sources/kuma/. /dest/'
docker start uptime-kuma
```

`/sources` étant en lecture seule, Backrest ne peut pas restaurer directement dans un volume : c'est voulu.

## Stack `jellyfin`

Films et séries sur `http://100.124.153.20:8096`, par Tailscale uniquement, sans variable Portainer. Le serveur envoie les fichiers tels quels (lecture directe) : c'est l'appareil qui décode. Sur le Legion, utiliser l'application Jellyfin pour Windows plutôt que le navigateur, qui oblige plus souvent le serveur à convertir.

- **Pas d'iGPU** : Ivy Bridge n'accélère ni HEVC ni AV1, et la lecture directe n'en a pas besoin. S'il en faut un jour : l'iGPU Intel est `/dev/dri/by-path/pci-0000:00:02.0-render` (`renderD129` au 16/12 ; `renderD128` est la GT 740M).
- **Durcissement** : utilisateur 1000, racine et médias en lecture seule, aucune capacité. Jellyfin ne peut donc ni supprimer un média, ni écrire d'affiches à côté des fichiers. Le job CI `jellyfin-demarrage` vérifie que l'image démarre ainsi.
- **Volume de médias provisoire** : `jellyfin_media` est sur le SSD partagé avec tout Docker. S'en tenir à quelques fichiers de test, 20 Go au plus (aucun quota ne l'impose). Un disque dédié le remplacera avant les téléchargements automatiques.
- **Sauvegarde** : `jellyfin_config` (comptes, bibliothèques, historique de lecture) n'est pas encore dans Backrest. À ajouter une fois la stack créée : un volume externe absent empêcherait `backrest` de démarrer.

### Mise en route (une fois)

1. Portainer, juste après la fusion : créer la stack Git `jellyfin` (dépôt `MaKSiiMe/homelab`, `main`, `jellyfin/compose.yml`, GitOps polling 5 min), sans variable.
2. Ouvrir `http://100.124.153.20:8096` **tout de suite** et créer le compte administrateur : d'ici là, l'assistant est ouvert à tout le tailnet.
3. Copier un ou deux films depuis le WSL, rangés en `films/Titre (Année)/Titre (Année).mkv` (séries : `series/Titre (Année)/Season 01/Titre S01E01.mkv`) :

   ```bash
   tar cf - -C <dossier qui contient films/> films | ssh s56c 'docker run --rm -i -v jellyfin_media:/media alpine:3.22 tar xf - -C /media'
   ```

4. Tableau de bord → Bibliothèques : `/media/films` (Films) et `/media/series` (Séries).
5. Lancer un film sur le Legion : le tableau de bord doit afficher « Lecture directe ».
6. Kuma : sonde HTTP sur `http://100.124.153.20:8096/health`.

## Stack `glance`

Page d'accueil `http://100.124.153.20:8082`, par Tailscale, sans authentification. Glance `v0.8.8`, config en ligne dans le compose (incrémenter `homelab.config-rev` après modification). Les variables des templates Go s'écrivent `$$x` (Compose rend `$x`) ; jamais `${…}`, que Glance comme Compose interprètent.

- **Serveur** (première page)
  - **Santé** : CPU, charge, RAM, swap, disques `/` et `/var/lib/docker`, températures CPU et SSD, uptime. Une seule requête Prometheus : chaque série porte une étiquette `k` (`label_replace`), lue ensuite par un chemin gjson (``.JSON.Float `data.result.#(metric.k=="cpu").value.1` ``).
  - **Alertes** : `GET /api/v2/alerts` d'Alertmanager, filtre `alertname!="Watchdog"`, hors silences et inhibitions.
  - **Favoris** : Serveur, Dev, Projets.
  - Trois widgets `monitor` (Observabilité, Outils, Apps), vérifiés toutes les minutes. Glance interroge chaque service par `100.124.153.20` (ou par l'URL Funnel), comme un visiteur. Portainer a `allow-insecure` (certificat autosigné) ; Satisfactory a `alt-status-codes: [401]` (protégé par une clé, il répond 401 quand il est en ligne). Ajouter un service : une entrée `sites`, en vérifiant d'abord l'URL depuis un conteneur, par exemple `docker run --rm alpine:3.22 wget -S -O /dev/null <url>`.
  - **Serveurs de jeu** : Trackmania d'après l'API publique de PitWall (`/api/state` : map, mode, joueurs, cup en cours) ; Minecraft d'après cAdvisor : `minecraft-paper` présent = en marche, seul `mc-router` présent = en veille (mc-router arrête le serveur après 10 min sans joueur et le relance à la connexion).
  - **Mémoire des conteneurs** : top 10 de `container_memory_working_set_bytes` (cAdvisor), rapporté à `container_spec_memory_limit_bytes`.
  - PR ouvertes et derniers commits de `homelab` (widget `repository`).
- **Veille** : Hacker News, blogs ML (Hugging Face, Google Research, Google DeepMind, BAIR, Lilian Weng, Simon Willison ; cache 1 h), papiers du jour de Hugging Face triés par votes (`/api/daily_papers`, à la place d'arXiv cs.LG, trop volumineux), selfh.st, versions des outils en place et à surveiller.
  - **GitHub** : top 10 des dépôts par étoiles gagnées, en onglets : semaine, mois (30 jours glissants, comme sur GitHub, pas le mois calendaire), Python, Rust et TypeScript sur la semaine. Lu par le service `trending`, cache 1 h.
  - **Hugging Face** : modèles et spaces en tendance (`/api/models` et `/api/spaces`, `sort=trendingScore`, sans jeton), cache 2 h.
- **Bittensor** : cours du TAO (widget `markets`, symbole Yahoo `TAO22974-USD`), prix alpha et coût d'inscription de SN44, fraîcheur et erreurs du collecteur `sn44` (Prometheus), versions de bittensor et subtensor.
- **API GitHub sans jeton** : 60 requêtes/h pour tout Glance. Environ 15 requêtes/h au pire (`repository` 30 min, `releases` 6 h) ; un widget de plus qui interroge GitHub doit garder une longue durée de cache.
- **Service `trending`** (`glance-trending`, `python:3.13-alpine`, script en ligne `trending_script`) : l'API GitHub ne donne pas les étoiles gagnées sur une période, et l'API d'OSS Insight a fermé le 04/12/2026. Le script lit la page `github.com/trending[/<langage>]?since=weekly|monthly` (une requête par onglet et par heure, hors du quota de l'API), la trie par étoiles gagnées et sert `GET /trending?since=…&language=…&limit=10`. Aucun port publié : Glance le joint par `http://trending:8080`. Le résultat en cache est servi tout de suite et rafraîchi en arrière-plan ; si GitHub est injoignable, l'ancienne liste reste avec un bandeau rouge. Si GitHub change sa page et que rien n'est lu, le widget affiche une erreur plutôt qu'une liste vide : adapter les regex en tête du script. Ajouter un langage : un onglet de plus dans le `group` avec `language: <slug de github.com/trending>`. Pas de filtre : la liste est celle de GitHub, contenu NSFW compris quand il y en a. Mémoire : 23 à 30 Mio mesurés en local, limite 64m.
- **Pas de r/selfhosted** : Reddit répond 403 aux requêtes non authentifiées venant du serveur, et `search` exige `app-auth` depuis la v0.8.7. Pour l'ajouter : une application Reddit de type « script », puis `app-auth` dans le widget `reddit`. L'ID et le secret iraient en variables Portainer, passées en variables d'environnement (écrites `$${VAR}` dans le compose).
- **Aucun accès au socket Docker**, aucun volume, aucun secret : Prometheus, Alertmanager et l'API publique de PitWall se lisent sans authentification sur le Tailnet. Backrest n'est pas affiché : son API exige une authentification.
- **Pas de `read_only`** : Compose refuse de copier une config `content` dans un service en lecture seule (voir la stack `logs`).
- **Healthcheck** : `wget --spider` sur `/api/healthz`. L'image finale est alpine, donc `wget` vient de busybox. L'endpoint renvoie 200 avec un corps vide : la sonde Kuma est une sonde HTTP simple, sans mot-clé.
- **Mémoire** : 128m au départ, 26 Mio mesurés au test du 08/12, 38 Mio le 17/12 (avant les six pages).
- **CI** : `glance config:validate`, avec l'image épinglée. Tester un template en local : binaire de la release, `glance --config glance.yml` puis `curl http://localhost:8080/api/pages/<page>/content/` (le WSL atteint le Tailnet).

## Stack `changedetection`

changedetection.io `0.71.5` sur `http://100.124.153.20:8083`, par Tailscale. **Au premier accès, définir un mot de passe** (Settings → Général).

- **Sans navigateur** : ni `PLAYWRIGHT_DRIVER_URL`, ni `WEBDRIVER_URL`. Le fetcher HTTP simple suffit pour des API JSON. Une page rendue en JavaScript demanderait un conteneur navigateur en plus.
- **Notifications Discord** : le webhook est un secret. **Il se saisit dans l'interface** (Settings → Notifications, URL Apprise `https://discord.com/api/webhooks/<id>/<jeton>`) et reste dans le volume `changedetection_data`, jamais dans ce dépôt.
- `FETCH_WORKERS=2` (10 par défaut), `BASE_URL` pour les liens des notifications, `TZ=Europe/Paris`, fonctions LLM et vérification de version désactivées.
- **Healthcheck** : en Python (`urllib`), puisque l'image python slim n'a ni curl ni wget. Il interroge `/`, qui redirige vers `/login` quand un mot de passe est défini, et `/login` répond aussi 200. `/worker-health` exigerait la connexion.
- **Mémoire** : 384m au départ. Au test du 08/12 : environ 105 Mio au repos, **pic à 255 Mio pendant la vérification du flux Ashby d'OpenAI** (886 offres), aucun dépassement.
- **Sauvegarde** : le volume n'est pas encore sauvegardé (à faire avec les autres volumes).

### Surveiller des offres d'emploi ML (Greenhouse, Lever, Ashby)

Les trois plateformes publient la liste des offres d'une entreprise en JSON public. Le slug `<org>` est le dernier élément de l'adresse de sa page carrières.

| Plateforme | URL à surveiller | Page carrières |
|---|---|---|
| Greenhouse | `https://boards-api.greenhouse.io/v1/boards/<org>/jobs` | `job-boards.greenhouse.io/<org>` |
| Lever | `https://api.lever.co/v0/postings/<org>?mode=json` | `jobs.lever.co/<org>` |
| Ashby | `https://api.ashbyhq.com/posting-api/job-board/<org>` | `jobs.ashbyhq.com/<org>` |

1. **Ajouter l'URL** (« Watch a new URL »), puis **Edit**.
2. **Filters & Triggers → « CSS/JSONPath/JQ/XPath Filters »** : coller le filtre de la plateforme. Il donne **une offre par ligne** (`titre | url`), **triée par URL**, si bien qu'un simple changement d'ordre ne déclenche rien.

   ```text
   # Greenhouse
   jqraw:[.jobs[] | select(.title | test("\\bML|machine learning|deep learning|computer vision|\\bAI engineer|data scien"; "i")) | {title: .title, url: .absolute_url}] | sort_by(.url) | .[] | "\(.title) | \(.url)"
   # Lever
   jqraw:[.[] | select(.text | test("\\bML|machine learning|deep learning|computer vision|\\bAI engineer|data scien"; "i")) | {title: .text, url: .hostedUrl}] | sort_by(.url) | .[] | "\(.title) | \(.url)"
   # Ashby
   jqraw:[.jobs[] | select(.title | test("\\bML|machine learning|deep learning|computer vision|\\bAI engineer|data scien"; "i")) | {title: .title, url: .jobUrl}] | sort_by(.url) | .[] | "\(.title) | \(.url)"
   ```

3. **Ne notifier que les nouvelles offres** : dans Filters & Triggers, cocher seulement **« Added lines »**, et décocher « Replaced/changed lines » et « Removed lines ». changedetection calcule alors le diff et ne garde que les lignes ajoutées : une offre retirée ne notifie pas, et la notification contient exactement la ligne de la nouvelle offre.
4. **Fréquence** : une vérification par jour suffit (« Time between check »). **Notification** : le webhook Discord des réglages généraux.

**Testé le 08/12 dans l'image 0.71.1**, avec le module `diff` de changedetection et une vraie vérification par son API :

| Cas | `jqraw:` (filtres ci-dessus) | `jq:` (tableau JSON) |
|---|---|---|
| Offre ajoutée en fin ou au milieu | notifie, avec la ligne `titre \| url` | notifie, mais avec des fragments de JSON (`},`, `{`, `"title": …`) |
| Offre retirée | ne notifie pas | ne notifie pas |
| Simple changement d'ordre | ne notifie pas | ne notifie pas |
| Première offre dans une liste vide | **notifie** | **ne notifie pas** |

D'où `jqraw:` : notifications lisibles, et la première offre n'est pas manquée.

**Ce que garde le filtre**, essayé le 08/12 sur de vraies offres. Les offres ont été extraites avec `curl` sur l'API, puis filtrées en local avec la même expression ; Ashby a aussi été vérifié par une vraie vérification changedetection (68 lignes, sans erreur) :

| Plateforme (entreprise) | Offres | Gardées |
|---|---|---|
| Greenhouse (Anthropic) | 681 | 22 |
| Lever (Spotify) | 108 | 14 |
| Ashby (OpenAI) | 886 | 68 lignes (56 intitulés distincts) |

- **Gardés**, par exemple : « ML/Research Engineer, Safeguards », « Research Engineer, Machine Learning (Reinforcement Learning) », « Senior Machine Learning Engineer - Content Intelligence », « Applied AI Engineer », « Data Scientist - Music Mission ».
- **Écartés**, par exemple : « AI Outcomes Manager », « AI Deployment Manager », « AI Support Engineer », « Backend Engineer - Data Platform », « Research Scientist - PhD, Personalization ».
- **Points à savoir :**
  - `\bAI engineer` garde beaucoup d'« Applied AI Engineer » (déploiement client), ainsi que « AI Engineering Manager », puisque c'est un préfixe.
  - `data scien` garde aussi des postes d'analytique métier.
  - Un « Research Scientist » sans ML dans l'intitulé est écarté.
  - `\bML` ne correspond ni à « HTML » ni à « XML ».
  - Pour ajuster, modifier l'expression dans `test(…)` des trois filtres.
- **Ashby** répond 403 à certains clients (le `urllib` de Python par défaut), mais pas au fetcher de changedetection. En cas d'erreur sur un suivi, regarder « last error » dans l'interface.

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
