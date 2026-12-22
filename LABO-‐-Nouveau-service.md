## Modification du docker-compose pour l'ajout des microservices

```text
ms-payroll-employees-patch:
   <<: *employees-service
   build: ms-patch
   container_name: ms-payroll-employees-patch`
```

## Modification du nginx.conf de la gateway

```text
upstream microservice_patch {
        server ms-payroll-employees-patch:8080;
    }

    map $request_method $upstream_service {
        GET     microservice_get;
        POST    microservice_post;
        PUT     microservice_put;
        DELETE  microservice_delete;
        PATCH   microservice_patch;
        default "";
    }
```

## Création du répertoire ms-patch

`mkdir ms-patch`

## Copie du dockerfile d'un autre microservice

`sudo cp ms-put/Dockerfile ms-patch/Dockerfile`

## Mise en place des fichiers de patch 

### Installation de unzip 

`sudo apt install unzip`

### Copie des fichiers

`wget https://github.com/user-attachments/files/36446412/ms-patch.z`

### Unzip du document

`unzip ms-patch.zip` 

### Supression du ZIP 

`sudo rm ms-patch.zip`

### Déplacement des fichiers sur le repéretoire ms-patch

`mv ms-patch/* .`

### Supression du dossier inutile de copie 

`rm -r ms-patch/`

## Build des changement apporter au ngix

`sudo docker compose build`

## Relancement des containers 

`sudo docker compose up -d`

## Eteindre la gateway 

`sudo docker compose down ms-payroll-api-gateway`

## Rallumer le service

`sudo docker compose up ms-payroll-api-gateway`

## Test du service 

`curl -i -X PATCH localhost/api/v1/employees/1`