## Copie sample.env en .env

`sudo cp sample.env .env`

## Lancement du docker compose

`sudo docker compose up -d`

## Test d'affichage de la liste des employées 

`curl -X GET localhost/api/v1/employees`