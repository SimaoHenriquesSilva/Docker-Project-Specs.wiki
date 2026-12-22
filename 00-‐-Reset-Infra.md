## Arreter tout les containers

`sudo docker stop $(sudo docker ps -a -q)`

## Reset toute l'infra

`sudo docker stop $(sudo docker ps -a -q)`

## Vérifier 

`sudo docker ps -a`

## Suppression du repo 

`sudo rm -f "directory"`

## Probleme spécifique DB

Si la database n'a pas été crée après l'avoir supprimer il faut relancer un microservice :

`sudo docker restart "id"`

Retester ensuite.

## Reset modifier :
`docker system prunes -a --volumes'
