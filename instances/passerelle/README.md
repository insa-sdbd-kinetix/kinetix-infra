# Passerelle Kinetix

Caddy sert de point d’entrée pour le front et l’API. Chaque fusion sur
`main` qui modifie ce dossier déclenche le workflow **Déployer la passerelle**.
Le runner télécharge les images, applique la configuration et vérifie
`/api/health`. Vérifier aussi que l’interface s’affiche après le déploiement.

## Résultats de match

L’API lit les paires `<id>.json` et `<id>.analyse.json` du dossier
`/srv/resultats` de la VM, monté en lecture seule. Les fichiers sont copiés
à la main, hors Git, et doivent être lisibles par tous (`chmod 644`). L’API
prend en compte un nouveau match sans redémarrage. Dossier vide :
l’historique est vide.

## Exports

L’API écrit les exports dans le volume Docker nommé `api-exports`, monté sur
`/exports`. Ne pas le remplacer par un dossier de la VM appartenant à root :
les exports répondraient 503. L’API limite le volume à 2 Go et supprime les
exports après 30 jours.

## Changer de version

1. Relever le SHA complet (40 caractères) du commit publié par une exécution
   réussie du workflow **Image API** dans `kinetix-backend` ou **Image front**
   dans `kinetix-front`. Chaque service a son propre SHA.
2. Sur une branche de `kinetix-infra`, remplacer uniquement le tag du service
   concerné dans `compose.yaml` par `sha-<SHA complet>`.
3. Depuis `instances/passerelle`, avec Docker connecté à GHCR en lecture,
   vérifier la configuration et les deux images avant de fusionner.

```powershell
docker compose config --quiet
if ($LASTEXITCODE -ne 0) { throw "Configuration Compose invalide" }
foreach ($image in (docker compose config --images api front)) {
    docker buildx imagetools inspect $image
    if ($LASTEXITCODE -ne 0) { throw "Image à vérifier sur GHCR : $image" }
}
```

En cas d’erreur, suspendre la fusion. Une erreur 401 indique que l’accès
au registre doit être vérifié. Elle ne permet pas de conclure que le tag manque.

## Revenir en arrière

Depuis ce dossier, utiliser `git log -p -- compose.yaml` pour retrouver
les tags du dernier déploiement fonctionnel. Sur une nouvelle branche,
recopier les anciens tags des services concernés, refaire les vérifications
ci-dessus puis fusionner la correction pour relancer le déploiement.

Si la version précédente utilisait `latest`, retrouver le tag `sha-…`
associé à l’empreinte de l’image déployée à l’époque dans GHCR.
Réutiliser `latest` ne garantit pas de retrouver cette version.
