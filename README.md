# Wiki InscryptionAPI

## Déploiement sur GitHub Pages

1. Envoyez les fichiers du site sur la branche `main` de votre dépôt GitHub.
2. Dans **Settings > Pages**, choisissez **GitHub Actions** comme source de déploiement.
3. Le workflow **Déployer sur GitHub Pages** se lance à chaque modification de `main`. Vous pouvez aussi le lancer manuellement depuis l’onglet **Actions**.
4. Retrouvez l’adresse du site dans **Settings > Pages** ou dans le résultat du workflow.

Le workflow publie directement les fichiers HTML existants à la racine du dépôt ; il ne régénère pas le site avec DocFX. Si votre branche principale porte un autre nom, adaptez le déclencheur du workflow.
