## Arreter tout les containers

`sudo docker stop $(sudo docker ps -a -q)`

## Tout down 

`docker compose down -v`

## Reset toute l'infra

`docker system prune -a --volumes`

## Vérifier 

`sudo docker ps -a`

## Suppression du repo 

`sudo rm -rf "directory"`

## Probleme spécifique DB

Si la database n'a pas été crée après l'avoir supprimer il faut relancer un microservice :

`sudo docker restart "id"`

Retester ensuite.
