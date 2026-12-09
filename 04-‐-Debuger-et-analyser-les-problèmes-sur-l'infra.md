## BuildKit issue (Windows)

### Hard reset Docker build state 

`docker compose down --remove-orphans
docker builder prune -f
docker system prune -f`


### Désactivation de l'état de BuildKit

`set DOCKER_BUILDKIT=0
docker compose build
docker compose up`
