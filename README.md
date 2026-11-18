# kinetix-infra

Déploiement de Kinetix sur le projet OpenStack. Ce dépôt indique à tout moment quelle version de chaque service tourne en production.

| Dossier | Instance | Conteneurs |
|---|---|---|
| `instances/passerelle` | 4 vCPU, 4 Go | `caddy`, `api`, `auth` |
| `instances/donnees` | 4 vCPU, 4 Go | `postgresql`, `redis`, `seaweedfs` |
| `instances/vision` | 12 vCPU, 12 Go | `vision` |
| `instances/traitement` | 4 vCPU, 4 Go | `converter`, `export` |

Le dossier `metriques` contient la collecte des indicateurs DevOps.

## Démarrer

```bash
pip install pre-commit
pre-commit install
```

## Règles

- Aucun secret dans ce dépôt : seuls les fichiers `.env.example` sont versionnés.
- Chaque image est référencée par une version précise, jamais par `latest`.
- Revenir à la version précédente se fait avec `git revert`.
