# church-deploy

Dépôt **public** qui sert uniquement à lancer les déploiements de la plateforme COM ICC Montréal
(minutes GitHub Actions gratuites pour les dépôts publics).

- Ce dépôt ne contient **aucun code ni aucune donnée** : le flux va chercher le code dans le dépôt privé
  (jeton en lecture seule), déploie, puis efface tout.
- **Site d'essai** : Actions → « Déployer le site d'essai » → Run workflow (choisir la branche du dépôt privé).
- **Production** (seulement avec l'accord de Joël) : Actions → « Déployer la production » → branche ou étiquette,
  et écrire `PRODUCTION` pour confirmer. Les tests passent avant le déploiement.

Secrets requis : `CLOUDFLARE_API_TOKEN`, `CHURCH_REPO_TOKEN`.
