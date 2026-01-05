# Variables
IMAGE_NAME = ghcr.io/darkmatterproduction/nobigo-admin-frontend:latest
COMPOSE = docker compose

.PHONY: up down restart build logs ps clean pull shell

# Start containers in the background
up:
	$(COMPOSE) up -d

# Stop and remove containers
down:
	$(COMPOSE) down

# Restart the service
restart:
	$(COMPOSE) restart

# Build or Rebuild the image locally (if Dockerfile is present)
build:
	$(COMPOSE) build --no-cache

# Pull the latest image from GHCR
pull:
	$(COMPOSE) pull

# View real-time logs
logs:
	$(COMPOSE) logs -f

# Check container status
ps:
	$(COMPOSE) ps

# Enter the container shell for debugging
shell:
	$(COMPOSE) exec frontend sh

# Full reset: Stop, remove volumes, and remove images
clean:
	$(COMPOSE) down -v --rmi all

# Shortcut for updating to the newest version from GHCR
update: pull up