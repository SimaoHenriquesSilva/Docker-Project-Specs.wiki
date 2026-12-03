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