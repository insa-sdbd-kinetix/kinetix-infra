# vision

Pipeline vision (image `ghcr.io/insa-sdbd-kinetix/kinetix-vision`), lancé à la demande sur la VM vision.

## Préparer la VM (une fois)

```bash
sudo mkdir -p /srv/kinetix-vision/donnees/modeles /srv/kinetix-vision/resultats /srv/kinetix-vision/captures
sudo chown -R 1000:1000 /srv/kinetix-vision   # l'utilisateur du conteneur a l'uid 1000
```

Données du match 128057 (SoccerTrack v2, sous licence : elles restent sur la VM) :

```bash
docker compose pull
docker compose run --rm --entrypoint hf vision download atomscott/soccertrack-v2 \
  --repo-type dataset --local-dir donnees/soccertrack_v2 \
  --include "mot/clips/128057.mp4" "mot/128057.txt" "raw/128057/*"
```

Le modèle `donnees/modeles/yolo11n.pt` est téléchargé automatiquement au premier lancement.

## Lancer V1

```bash
time docker compose run --rm vision donnees/soccertrack_v2/mot/clips/128057.mp4 \
  --match 128057 --video-id v1 --debut 400 --fin 1150
```

Le résultat arrive dans `/srv/kinetix-vision/resultats/`.
