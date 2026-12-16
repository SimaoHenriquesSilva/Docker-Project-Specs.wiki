## Arreter tout les containers

`sudo docker stop $(sudo docker ps -a -q)`

## Reset toute l'infra

`sudo docker stop $(sudo docker ps -a -q)`

## Vérifier 

`sudo docker ps -a`