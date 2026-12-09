## Création des images :

`docker compose build`

```text
[+] Build completed (5/5)

✔ ms-payroll-employees-delete
✔ ms-payroll-api-gateway
✔ ms-payroll-employees-get
✔ ms-payroll-employees-post
✔ ms-payroll-employees-put
```
### Vérification :

`docker images`

```text
IMAGE                                                     ID             DISK USAGE   CONTENT SIZE   EXTRA
IMAGE                                                     ID             DISK USAGE   CONTENT SIZE   EXTRA
docker-project-specs-ms-payroll-api-gateway:latest        2ff67a049a7b        102MB         28.8MB    U
docker-project-specs-ms-payroll-employees-delete:latest   145b49f7537d        526MB          157MB    U
docker-project-specs-ms-payroll-employees-get:latest      5bcebec41c43        526MB          157MB    U
docker-project-specs-ms-payroll-employees-post:latest     7defba586f37        526MB          157MB    U
docker-project-specs-ms-payroll-employees-put:latest      6b4ea586e3d2        526MB          157MB    U
mysql:8.0                                                 7dcddc01f13b        1.1GB          249MB    U
```

## Démarage de l'infrastructure
`docker compose build`
```text
[+] up 6/6
 ✔ Container ms-payroll-database         Healthy                                                                    0.0s
 ✔ Container ms-payroll-employees-delete Healthy                                                                   16.2s
 ✔ Container ms-payroll-employees-get    Healthy                                                                   15.8s
 ✔ Container ms-payroll-employees-post   Healthy                                                                   16.7s
 ✔ Container ms-payroll-employees-put    Healthy                                                                   16.0s
 ✔ Container ms-payroll-api-gateway      Started                                                   7dcddc01f13b        1.1GB          249MB    U
```

`docker ps -a`
```text
CONTAINER ID   IMAGE          COMMAND                  CREATED      STATUS                        PORTS                                 NAMES
c4557f83d54d   413c13aa761c   "/docker-entrypoint.…"   5 days ago   Up About a minute (healthy)   0.0.0.0:80->80/tcp, [::]:80->80/tcp   ms-payroll-api-gateway
379adfd87516   1c40d6f62f5c   "java -jar app.jar"      5 days ago   Up About a minute (healthy)   8080/tcp                              ms-payroll-employees-delete
7d881456c20a   185a61f1a93c   "java -jar app.jar"      5 days ago   Up About a minute (healthy)   8080/tcp                              ms-payroll-employees-put
e100c5f29ed4   cea3b123b13c   "java -jar app.jar"      5 days ago   Up About a minute (healthy)   8080/tcp                              ms-payroll-employees-post
367adfde57f3   e24b7cbf3588   "java -jar app.jar"      5 days ago   Up About a minute (healthy)   8080/tcp                              ms-payroll-employees-get
0ab2b55caabe   mysql:8.0      "docker-entrypoint.s…"   5 days ago   Up 3 minutes (healthy)        3306/tcp, 33060/tcp                   ms-payroll-database
```
`docker network ls`
```text
NETWORK ID     NAME                           DRIVER    SCOPE
0888c1f0a07f   bridge                         bridge    local
c3a0c7314cd3   docker-project-specs_backend   bridge    local
62bb55ca1604   host                           host      local
4f28c523716e   none                           null      local
```


`docker volume ls`
```text
DRIVER    VOLUME NAME
local     docker-project-specs_mysql-payroll-data
```


