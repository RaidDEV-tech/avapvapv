# Raid DRP APV

Statische React/Vite website voor de regels en Discord-links van Diamond Roleplay.

Deze versie gebruikt geen API, geen backend en geen API keys. Je kunt hem direct bouwen en deployen via GitHub Pages.

## Lokaal draaien

```bash
npm install
npm run dev
```

## Build maken

```bash
npm run build
```

De statische bestanden komen in de map `dist/`.

## Deployen op GitHub Pages

1. Push deze projectmap naar een GitHub repository.
2. Ga in GitHub naar **Settings → Pages**.
3. Kies bij **Build and deployment** voor **GitHub Actions**.
4. Maak het bestand `.github/workflows/deploy.yml` aan met de workflow hieronder.
5. Push naar de `main` branch. GitHub bouwt en publiceert de site automatisch.

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./dist

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

## Belangrijk

Omdat `vite.config.ts` `base: './'` gebruikt, werkt de build ook wanneer de site onder een repository-pad draait, bijvoorbeeld:

```text
https://gebruikersnaam.github.io/naam-van-repository/
```
