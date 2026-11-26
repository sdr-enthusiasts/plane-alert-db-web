# plane-alert-db-web

Search page for [plane-alert-db](https://github.com/sdr-enthusiasts/plane-alert-db), the list of interesting aircraft used by [Plane-Alert](https://github.com/sdr-enthusiasts/docker-planefence). Live at **<https://db.plane-alert.com/>**.

- Search by hex, registration, operator, type or tag, or filter by category
- Click a row to see the aircraft's photos
- The pencil next to each aircraft opens its line of the CSV in GitHub's web editor, so fixing an entry is a quick pull request

Made for [plane-alert-db#123](https://github.com/sdr-enthusiasts/plane-alert-db/issues/123).

## Running it

```yaml
services:
  plane-alert-db-web:
    image: ghcr.io/sdr-enthusiasts/plane-alert-db-web:latest
    container_name: plane-alert-db-web
    restart: unless-stopped
    ports:
      - 8080:80
    environment:
      - UPDATE_INTERVAL=3h
    tmpfs:
      - /run:exec,size=64M
```

Then open `http://<host>:8080`. Images are built for amd64 and arm64.

| Variable | Default | What it does |
| --- | --- | --- |
| `UPDATE_INTERVAL` | `3h` | How often to check plane-alert-db for a new commit (any `sleep` duration) |

## How it works

A small service in the container asks GitHub for the latest commit of plane-alert-db every `UPDATE_INTERVAL`. When it changed, it downloads `plane-alert-db.csv` and `plane_images.csv` and nginx serves the local copy, so visitors never hit GitHub. Until the first download works (e.g. no network at boot) it retries every minute.

Everything else happens in the browser: plain HTML, CSS and JavaScript in [`web/`](web), no build step. The container is based on [docker-baseimage](https://github.com/sdr-enthusiasts/docker-baseimage).

## License

[MIT](LICENSE)
