# :shield: Gestion des secrets

## Développement

Les secrets au niveau du développement sont stockés dans le dossier [encryptedFiles](https://github.com/ApplETS/Notre-Dame/tree/master/encryptedFiles)

Les clés de décryptage sont stockés dans [env_variables](https://etsmtl365-my.sharepoint.com/:u:/r/personal/applets_ens_etsmtl_ca/Documents/ApplETS/Projets/D%C3%A9veloppement/Notre-Dame/Variables%20d%27environnement/env_variables.sh?csf=1&web=1&e=UP1Y4b).sh?csf=1&web=1&e=UP1Y4b) qui contient les secrets.

Ce fichier est décripté par le script [decrypt.sh](https://github.com/ApplETS/Notre-Dame/blob/master/scripts/decrypt.sh)

## Déploiement continue

Les secrets pour le déploiement continue sont stockés dans des secrets Github et utilisés dans les scripts de développement et déploiement continue).
- Les clés de décryptage sont définies dans le fichier env_variables.sh.
- Le script decrypt.sh déchiffre ces fichiers chiffrés.

> Remarque : env_variables.sh contient des informations sensibles. Il ne doit pas être commité ni partagé publiquement.

## Déploiement continu

- Les secrets pour l’intégration et le déploiement continu sont gérés via les secrets GitHub.
- Ils sont utilisés par les workflows et les scripts CI/CD sans être stockés dans le dépôt.

## Bonnes pratiques

- Ne jamais committer de secrets en clair dans le dépôt.
- Vérifier que les fichiers sensibles sont exclus du contrôle de version.
- Restreindre l’accès aux clés de décryptage aux personnes autorisées seulement.
- Préférer des secrets gérés et chiffrés plutôt que des valeurs codées en dur.