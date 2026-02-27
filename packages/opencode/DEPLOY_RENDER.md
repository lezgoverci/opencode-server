# Deploy opencode server on Render

## Prerequisites

- A Render account
- Your repo pushed to GitHub/GitLab

## One-click via Blueprint

1. In Render, click `New +` -> `Blueprint`.
2. Select this repository.
3. Render will detect `render.yaml` and create `opencode-server`.
4. Wait for initial build and deploy.

## Verify

- Health check:
  - `https://<your-render-domain>/global/health`
- Expected response:
  - `{"healthy":true,"version":"..."}`

## Auth

- `OPENCODE_SERVER_PASSWORD` is generated automatically by Render.
- `OPENCODE_SERVER_USERNAME` defaults to `opencode`.
- For API calls, use HTTP Basic Auth with those credentials.

## Notes

- This setup runs with Docker (`Dockerfile.render`) and binds to `0.0.0.0:$PORT`.
- A persistent disk is mounted at `/var/data` and wired to XDG paths so opencode data survives restarts.
