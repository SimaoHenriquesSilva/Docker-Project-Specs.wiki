## Afficher tout les employées :

`curl -X GET localhost/api/v1/employees`

```text
[]
```

## Ajouter un employée

`curl -i -X POST localhost/api/v1/employees \
    -H "Content-type:application/json" \
    -d "{\"name\": \"Russel George\", \"role\": \"gardener\"}"`

```text
    -H "Content-type:application/json" \
    -d "{\"name\": \"Russel George\", \"role\": \"gardener\"}"
HTTP/1.1 201
Server: nginx/1.31.10
Date: Wed, 09 Dec 2026 12:31:55 GMT
Content-Type: application/json
Transfer-Encoding: chunked
Connection: keep-alive
Location: /api/v1/employees/2

{"id":2,"name":"Russel George","role":"GARDENER"}
```

## Remplacer le rôle d'un employée 

`curl -i -X PUT localhost/api/v1/employees/1 \
    -H "Content-type:application/json" \
    -d "{\"name\": \"Russel George\", \"role\": \"f1 driver\"}"`

```text
    -H "Content-type:application/json" \
    -d "{\"name\": \"Russel George\", \"role\": \"f1 driver\"}"
HTTP/1.1 500
Server: nginx/1.31.10
Date: Wed, 09 Dec 2026 12:32:41 GMT
Content-Type: application/json
Transfer-Encoding: chunked
Connection: keep-alive

{"timestamp":"2026-12-09T12:32:41.204+00:00","status":500,"error":"Internal Server Error","path":"/api/v1/employees/1"}
```

### Affichage des employées à nouveaux 

`curl -X GET localhost/api/v1/employees | jq`

```text
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed
100     51   0     51   0      0   6313      0                              0
[
  {
    "id": 2,
    "name": "Russel George",
    "role": "GARDENER"
  }
]
```

`curl -i -X DELETE localhost/api/v1/employees/1`

```text
HTTP/1.1 404
Server: nginx/1.31.10
Date: Wed, 09 Dec 2026 12:34:32 GMT
Content-Type: text/plain;charset=UTF-8
Content-Length: 25
Connection: keep-alive
```

## Envoie d'une requête à un micro service

`docker compose down ms-payroll-employees-delete`

```text
[+] down 2/2
 ✔ Container ms-payroll-employees-delete Removed                                                                    0.3s
 ! Network docker-project-specs_backend  Resource is still in use    
```

`curl -i -X DELETE localhost/api/v1/employees/1`

```text
HTTP/1.1 503 Service Temporarily Unavailable
Server: nginx/1.31.10
Date: Wed, 09 Dec 2026 12:36:12 GMT
Content-Type: application/json
Content-Length: 51
Connection: keep-alive
```

## HTTP verbose en dehors de l'appli 

`curl -X OPTIONS localhost`

```text
<html>
<head><title>405 Not Allowed</title></head>
<body>
<center><h1>405 Not Allowed</h1></center>
<hr><center>nginx/1.31.10</center>
</body>
</html>
```



