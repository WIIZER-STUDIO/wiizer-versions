# Version checker Wiizer — manifeste des versions

Système « à jour / mise à jour disponible » affiché dans la console serveur de
l'acheteur, sur le standard FiveM/RedM (`GetResourceMetadata('version')` +
`PerformHttpRequest` vers un manifeste JSON + comparaison semver + `print`).

## Fonctionnement

1. Chaque ressource `wiizer_*` embarque `version_check.lua` (fichier **identique**,
   autonome, sans dépendance) déclaré en `server_script` dans son `fxmanifest.lua`.
2. Au démarrage (puis toutes les 6 h), il lit sa version locale (`version '...'`
   du fxmanifest) et va chercher `versions.json` sur GitHub raw.
3. Il compare et imprime dans la console serveur :
   - `^2 a jour (vX.Y.Z)` si identique ;
   - `^1 MISE A JOUR DISPONIBLE : vX -> vY` + le lien de téléchargement si obsolète ;
   - `^3` avertissement si build local plus récent (dev) ou si le check échoue.
   - En cas de panne réseau / JSON invalide : **la ressource tourne quand même**.

## Publier le manifeste (une fois)

1. Crée un repo GitHub **public** (ex: `Wiizer-Studio/wiizer-versions`).
2. Pousses-y ce `versions.json` à la racine.
3. Vérifie que l'URL raw répond :
   `https://raw.githubusercontent.com/Wiizer-Studio/wiizer-versions/main/versions.json`
4. Reporte cette URL dans la constante `MANIFEST_URL` en tête de chaque
   `version_check.lua` (si tu changes d'org/repo).

## À chaque release d'une ressource

1. Monte le champ `version` dans le `fxmanifest.lua` de la ressource.
2. Monte le même numéro dans `versions.json` (champ `version` de la ressource).
3. Mets à jour le champ `download` si le lien Keymaster/portal change.
4. Commit + push le `versions.json` : tous les serveurs des acheteurs verront la
   mise à jour au prochain redémarrage (ou dans les 6 h).

> Le `download` par défaut pointe vers `portal.cfx.re/assets/granted-assets`
> (la page « assets accordés » côté acheteur depuis la bascule Keymaster→Portal de
> décembre 2025). Remplace-le par ton lien produit si tu préfères.
