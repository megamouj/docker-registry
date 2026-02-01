# 🐳 Private Docker Registry with UI (Docker Compose)

This repository provides a simple, self-hosted Docker Registry using Docker Compose, bundled with a web-based UI for browsing images and tags.

With a single command, anyone can run their own private Docker registry locally or on a server.

---

## Features

- Official Docker Registry (`registry:2`)
- Web UI powered by `joxit/docker-registry-ui` (https://github.com/Joxit/docker-registry-ui)
- Persistent storage using Docker volumes
- Easy setup with Docker Compose
- Fully private and self-hosted

---

## Requirements

- Docker
- Docker Compose (v2 recommended)

Verify installation:

docker --version  
docker compose version

---

## Quick Start

Clone the repository:

git clone https://github.com/megamouj/docker-registry.git  
cd docker-registry

Start the registry:

docker compose up -d

---

## Access

Docker Registry:
- http://localhost:5000

Registry UI:
- http://localhost:5080

The UI allows you to browse repositories, view tags, and inspect image metadata.

---

## Using the Registry

Tag an image:

docker tag my-image:latest localhost:5080/my-image:latest

Push an image:

docker push localhost:5080/my-image:latest

Pull an image:

docker pull localhost:5080/my-image:latest

---

## Persistent Storage

Docker images are stored in a named Docker volume:

registry-data

This ensures data persists across container restarts.

---

## Services Overview

registry-server:
- Image: registry:2
- Port: 5000
- Stores Docker images

registry-ui:
- Image: joxit/docker-registry-ui
- Port: 5080
- Provides a web interface for the registry

Both services run on a private Docker network named `registry-net`.

---

## Security Notes

This setup is intended for local development or private networks.

For production use, consider adding:
- HTTPS / TLS
- Authentication
- Firewall rules

---

## Stop and Cleanup

Stop services:

docker compose down

Stop services and delete all data:

docker compose down -v

WARNING: This will permanently delete all stored images.

---

## Contributing

Contributions are welcome.  
Feel free to open issues or submit pull requests.

---

## License

MIT
