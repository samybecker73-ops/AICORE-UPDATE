# AICORE-UPDATE — canal stable public

Dépôt public des versions AICORE.

Le client AICORE consulte le manifeste :
`https://raw.githubusercontent.com/samybecker73-ops/AICORE-UPDATE/main/latest.json`

Ce dépôt contient :
- `latest.json` : version stable, notes, liens de téléchargement et SHA-256.
- Les GitHub Releases : paquets Windows amd64 et Linux amd64.
- `.github/workflows/publish-release.yml` : pipeline de publication.

Le code source reste dans le dépôt privé **AICORE**.

## Première configuration (une seule fois)

1. Dans le dépôt privé AICORE, téléverse `aicore-source.tar.xz` dans `source-bundle/aicore-source.tar.xz`.
2. Dans GitHub, crée un fine-grained Personal Access Token limité au dépôt privé `AICORE`, avec **Contents: Read-only**.
3. Dans ce dépôt public, ouvre Settings → Secrets and variables → Actions.
4. Ajoute le secret `AICORE_SOURCE_TOKEN` avec ce jeton.
5. Ouvre Actions → **Publish AICORE update** → Run workflow.
6. Pour la première publication, indique la version `0.7.2`, la source `main` et les notes de version.

Le workflow récupère le code privé, valide l'archive, exécute `go test ./...` et `go vet ./...`, compile Windows amd64 et Linux amd64, calcule les SHA-256, publie la GitHub Release et met à jour `latest.json`.

Le jeton est utilisé uniquement par GitHub Actions pour lire le dépôt privé. Il n'est jamais distribué dans l'application ou les paquets. Le client AICORE ne dépend que du manifeste public et des paquets publiés.
