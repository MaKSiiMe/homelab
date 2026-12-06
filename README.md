# homelab

Infrastructure du serveur `s56c-srv` (Debian 13, Docker + Portainer CE), gérée en GitOps : chaque dossier est une stack Git Portainer qui suit la branche `main` (polling 5 min).

| Dossier | Stack | Contenu |
|---|---|---|
| `monitoring/` | `monitoring` | Uptime Kuma, Dozzle, socket-proxy Docker en lecture seule |
| `metrics/` | `metrics` | Prometheus, Alertmanager, Grafana, node_exporter, cAdvisor, smartctl_exporter |
| `satisfactory/` | `satisfactory` | Calculateur d'usines Satisfactory (image ghcr, code dans `MaKSiiMe/satisfactory-calc`), accès par clé via Tailscale Funnel :8443 |
| `sn44/` | `sn44` | Collecteur de données du minage Bittensor SN44 (image `ghcr.io/maksiime/sn44-collector`, code dans `MaKSiiMe/sn44-miner`) et MLflow (suivi des entraînements) |

Les secrets ne sont jamais dans ce dépôt : ce sont des variables de la stack dans Portainer.

## Qui surveille quoi

| Question | Outil | Alerte |
|---|---|---|
| Le conteneur / le service répond-il ? | Uptime Kuma | Discord `#alertes` |
| Les ressources tiennent-elles (RAM, disque, CPU, température, SSD) ? | Prometheus → Alertmanager | Discord `#alertes` |
| Kuma est-il vivant ? | cron → healthchecks.io | Discord (healthchecks.io) |
| Prometheus et Alertmanager sont-ils vivants ? | alerte `Watchdog` → healthchecks.io | Discord (healthchecks.io) |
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

**MLflow** (`sn44-mlflow`) : suivi des entraînements lancés depuis le Legion, sur `http://100.124.153.20:5050` (Tailscale uniquement, sans authentification). Côté client : `MLFLOW_TRACKING_URI=http://100.124.153.20:5050`. Métadonnées (SQLite) et artefacts (~10 Mo par run) dans le volume `sn44_mlflow`. Le job runner de MLflow 3 est désactivé (`MLFLOW_SERVER_ENABLE_JOB_EXECUTION=false`) : il ajoutait ~2,3 Go de RAM pour des fonctions GenAI inutiles ici.

## Stack `satisfactory`

Site pour les 4 joueurs de la partie Satisfactory. Variable Portainer : `SATISFACTORY_CLE` (clé d'accès, 16 caractères minimum ; incrémenter `homelab.config-rev` après l'avoir changée). Publié sur Internet par Tailscale Funnel au port 8443 (`sudo tailscale funnel --bg --https=8443 http://127.0.0.1:8090`) ; le port 443 du Funnel est celui de VoxelPlace. Retirer : `sudo tailscale funnel --https=8443 off`.
