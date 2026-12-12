# taerugh.github.io

My personal website loosely based on [al-folio](https://github.com/alshedivat/al-folio).

## Local preview

Requires [Docker](https://docs.docker.com/get-docker/). Builds an image with the same Ruby and gems as the deploy workflow, then serves the site at `http://localhost:8080`, rebuilding on file changes (refresh the browser to see them):

```bash
docker compose up --build
```

If `localhost` shows nothing, use `http://0.0.0.0:8080` instead.

Restart the container (`docker compose restart`) after editing `_config.yml`.

## Formatting

```bash
npm install
npx prettier . --write
```

## Deployment

Pushing to `main` builds the site and deploys it with GitHub Pages Actions (`.github/workflows/deploy.yml`).
