# church-deploy

Dépôt **public** qui sert uniquement à lancer le déploiement du **site d'essai** de la plateforme COM ICC Montréal
(minutes GitHub Actions gratuites pour les dépôts publics).

- Ce dépôt ne contient **aucun code ni aucune donnée** : le flux va chercher le code dans le dépôt privé
  (jeton en lecture seule), déploie `com-icc-montreal-essai`, puis efface tout.
- Il ne peut **pas** déployer la production.
- Lancer : onglet **Actions** → « Déployer le site d'essai » → **Run workflow** (choisir la branche du dépôt privé).

Secrets requis : `CLOUDFLARE_API_TOKEN`, `CHURCH_REPO_TOKEN`.
