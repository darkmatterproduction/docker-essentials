# Variables
IMAGE_NAME = ghcr.io/darkmatterproduction/nobigo-admin-backend:latest
COMPOSE = docker compose
SERVICE = fast-api
STATIC_PATH = /app/static
BACKUP_DIR = backups
TIMESTAMP = $(shell date +%Y%m%d_%H%M%S)

.PHONY: up down restart pull logs ps shell migrate update clean

# Start the backend and adminer in background
up:
	$(COMPOSE) up -d

# Stop all services
down:
	$(COMPOSE) down

# Restart services
restart:
	$(COMPOSE) restart

# Pull latest images from GHCR
pull:
	$(COMPOSE) pull

# View live logs
logs:
	$(COMPOSE) logs -f fast-api

# Check status of containers
ps:
	$(COMPOSE) ps

# Enter the backend container shell
shell:
	$(COMPOSE) exec fast-api sh

# Run database migrations (Assumes you use Alembic)
# If you use a different command, replace 'alembic upgrade head'
migrate:
	$(COMPOSE) exec fast-api alembic upgrade head


#Build
build:
	$(COMPOSE) build --no-cache
# Full update: Pull new image and restart container
update: pull up

# Deep clean: Remove containers and orphaned images
clean:
	$(COMPOSE) down --remove-orphans
	docker image prune -f

#scale to 2 container
scale:
	$(COMPOSE) up -d --scale fast-api=2


backup-static:
	mkdir -p $(BACKUP_DIR)
	$(COMPOSE) exec $(SERVICE) sh -c "cd /app && zip -r /tmp/static_$(TIMESTAMP).zip static"
	docker cp $$($(COMPOSE) ps -q $(SERVICE)):/tmp/static_$(TIMESTAMP).zip $(BACKUP_DIR)/
	$(COMPOSE) exec $(SERVICE) rm /tmp/static_$(TIMESTAMP).zip
	@echo "✅ Static backup saved to $(BACKUP_DIR)/static_$(TIMESTAMP).zip"

restore-static:
	@if [ -z "$(FILE)" ]; then \
		echo "❌ Usage: make restore-static FILE=backups/static_YYYYMMDD_HHMMSS.zip"; \
		exit 1; \
	fi
	docker cp $(FILE) $$($(COMPOSE) ps -q $(SERVICE)):/tmp/static_restore.zip
	$(COMPOSE) exec $(SERVICE) sh -c "rm -rf $(STATIC_PATH) && unzip /tmp/static_restore.zip -d /app"
	$(COMPOSE) exec $(SERVICE) rm /tmp/static_restore.zip
	@echo "✅ Static folder restored from $(FILE)"