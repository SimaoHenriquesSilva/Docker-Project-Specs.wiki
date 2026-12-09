## BuildKit issue (Windows)

### Hard reset Docker build state 

`docker compose down --remove-orphans
docker builder prune -f
docker system prune -f`


### Désactivation de l'état de BuildKit

`set DOCKER_BUILDKIT=0
docker compose build
docker compose up`

## Vérifier les logs 

`docker compose logs -f <ms-name>`

## Build un seul microservice 

`docker compose build <microservice-name>`

## Tester la connection à la database 

`docker exec -it <microservice-name> sh
apt update
apt install -y mysql-client
mysql -h <microservice-name hosting mysql> -u <username> -p <passwd> <database>`

## Vérifier l'état de la gateway 

`docker exec -it ms-payroll-api-gateway curl http://localhost/health
curl http://localhost/health`

## Vérifier l'état des microservices 

`docker exec -it ms-payroll-employees-get curl http://localhost:8080/actuator/health
curl http://localhost:8080/actuator/health`