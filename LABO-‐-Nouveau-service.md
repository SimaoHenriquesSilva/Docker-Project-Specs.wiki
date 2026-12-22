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