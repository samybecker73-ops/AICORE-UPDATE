# AICORE-UPDATE — canal stable public

Dépôt public des versions AICORE.

Le client AICORE consulte le manifeste :
`https://raw.githubusercontent.com/samybecker73-ops/AICORE-UPDATE/main/latest.json`

Ce dépôt contient uniquement :
- `latest.json` : version stable, notes, liens de téléchargement et SHA-256.
- Les GitHub Releases : paquets Windows amd64 et Linux amd64.
- `.github/workflows/publish-release.yml` : pipeline de publication.

Le code source reste dans le dépôt privé **AICORE**.

## Première configuration (une seule fois)

1. Dans GitHub, crée un fine-grained Personal Access Token limité au dépôt privé `AICORE`, avec **Contents: Read-only**.
2. Dans ce dépôt, ouvre Settings → Secrets and variables → Actions.
3. Ajoute le secret `AICORE_SOURCE_TOKEN` avec ce jeton.
4. Dans le dépôt privé AICORE, téléverse l'archive `aicore-source.tar.xz` dans `source-bundle/aicore-source.tar.xz` (elle est fournie avec le pack de développement AICORE).
5. Ouvre Actions → **Publish AICORE update** → Run workflow.
6. Pour la première publication, indique la version `0.7.2`, la source `main` et les notes de version.

Le workflow :
- récupère le code privé ;
- vérifie et décompresse l'archive source ;
- exécute `go test ./...` et `go vet ./...` ;
- compile les serveurs Windows amd64 et Linux amd64 ;
- crée les deux paquets, calcule les SHA-256 et publie la GitHub Release ;
- met à jour `latest.json`.

Le jeton est utilisé uniquement par GitHub Actions pour lire le dépôt privé. Il n'est jamais distribué dans l'application ou les paquets. Le client AICORE ne dépend que du manifeste public et des paquets publiés.
