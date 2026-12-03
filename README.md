# AICORE-UPDATE — canal stable public

Dépôt public des versions AICORE.

Le client AICORE consulte le manifeste :
`https://raw.githubusercontent.com/samybecker73-ops/AICORE-UPDATE/main/latest.json`

Ce dépôt contient uniquement :
- `latest.json` : version stable, notes, liens de téléchargement et SHA-256.
- Les GitHub Releases : paquets Windows amd64 et Linux amd64.
- `.github/workflows/publish-release.yml` : pipeline de publication.

Le code source reste dans le dépôt privé **AICORE**.

## Première configuration

1. Dans GitHub, crée un fine-grained Personal Access Token limité au dépôt privé `AICORE`, avec **Contents: Read-only**.
2. Dans ce dépôt, ouvre Settings → Secrets and variables → Actions.
3. Ajoute le secret `AICORE_SOURCE_TOKEN` avec ce jeton.
4. Ouvre Actions → **Publish AICORE update** → Run workflow.
5. Pour le premier paquet, indique la version `0.7.1`, la source `main` et le bundle `source-bundle`.

Le jeton n'est utilisé que par GitHub Actions pour lire le dépôt privé. Il n'est jamais distribué dans l'application ou les paquets.
