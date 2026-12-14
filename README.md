# ngmap

Self-hosted offline map viewer powered by [Leaflet](https://leafletjs.com/) and [TileServer GL](https://github.com/maptiler/tileserver-gl), configured with Hawaii map tiles (`tiles/hi.mbtiles`) and live JSON coordinate polling for marker plotting.

## Overview

- **`html/`** — Leaflet web frontend (`index.html`, `arl.js`) that renders tiles from TileServer GL and polls coordinate feeds (`coords.json`, `test_coords.json`) every 2 seconds to update map markers.
- **`tiles/`** — Local `.mbtiles` dataset (`hi.mbtiles`) and Docker launch script (`start_server.sh`).

## Prerequisites

- Docker (originally tested on Debian 9 / Raspberry Pi OS; works on any modern Linux host with Docker)
- A web server such as Apache2 (or any static file server) to host `html/`

## Setup

### 1. Start the Tile Server

```bash
git clone https://github.com/ba5eem/ngmap.git
cd ngmap/tiles
bash start_server.sh
```

This runs `maptiler/tileserver-gl` on port `8080`, serving tiles from `tiles/hi.mbtiles`.

### 2. Configure & Serve the Frontend

If serving over a LAN rather than `localhost`, replace `localhost` in `html/index.html` with your host IP:

```bash
HOST_IP=$(hostname -I | awk '{print $1}')
sed -i -e "s/localhost/${HOST_IP}/g" html/index.html
```

Serve the `html/` directory with Apache2 (or `npx serve html`):

```bash
sudo apt update && sudo apt install -y apache2
sudo ufw allow 'WWW'
sudo cp -r html/* /var/www/html/
sudo systemctl enable --now apache2
```

### 3. Open the Map

Visit `http://<your-ip>/` in your browser to view the map and toggle between `coords` and `test_coords`.

## Notes

- **Docker on Debian / Raspberry Pi:** See the official [Docker Engine installation docs](https://docs.docker.com/engine/install/debian/) for current package setup.
