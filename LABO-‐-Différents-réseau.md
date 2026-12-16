## Création de réseau partagé

Dans le docker-compose.yml crée les différents réseau : (backend celui utiliser par les microservices | gateway celui de la gateway et db celui de la db). Le paramètre internal: true doit être présent sur db et backend car uniquement la gateway doit être accessible via l'extérieur.

```text
networks:
  backend:
    driver: bridge
    internal: true
  gateway:
    driver: bridge
  db:
    driver: bridge
    internal: true
```

## Assignation des réseaux créer

### Pour la gateway

La gateway doit pouvoir accèder aux microservices mais être dans un réseau différent pour ça il suffit de lui assigner son réseau + celui des microservices dans le docker compose.

```text
networks:
      - gateway
      - backend
```

### Pour les microservices

Les microservices doivent pouvoir utiliser la db et d'utiliser leur réseau donc pour ça il suffit de leur assigner le réseau de la db

```text
networks:
      - backend
      - db
```

### Pour la database

La database doit avoir son propre réseau et elle doit envoyer des données chez personne donc il suffit de mettre simplement son propre réseau uniquement

```text
networks:
      - db
```

## Tests

Pour tester maintenant il suffit de tenter de se connecter à la database depuis la gateway et depuis un microservice

### Depuis la gateway

La gateway à une image alpine donc les commandes différent de debian ou ubuntu il faut donc utiliser des commandes différents pour l'installation du client mysql.

Connection au container :

`docker exec -it ms-payroll-api-gateway sh`

Mise à jour des paquets :

`apk update`

Installation du paquet mysql-client :

`apk add mysql-client`

Connection à la database :

`mysql -h ms-payroll-database -u payroll -p payroll`

Résultat attendue :

```text
ERROR 2005 (HY000): Unknown server host 'ms-payroll-database' (-3)
```

### Depuis un microservice

Connection au container :

`docker exec -it ms-payroll-employees-get sh`

Mise à jour des paquets :

`apt update`

Installation du paquet mysql-client :

`apt install -y mysql-client`

Connection à la database :

`mysql -h ms-payroll-database -u payroll -p payroll`

Résultat attendue :

```text
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 243
Server version: 8.0.46 MySQL Community Server - GPL

Copyright (c) 2000, 2026, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql>
```

### Test de commande MYSQL :

Test d'affiche des tables avec la commande ci-dessous :
`SHOW TABLES;`

Résultat attendu via le microservice :

```text
+-------------------+
| Tables_in_payroll |
+-------------------+
| employees         |
| employees_seq     |
+-------------------+
2 rows in set (0.01 sec)
```

Afficher contenu d'une table :

`SELECT * FROM employees;`

Tester le port via tcpdump :

`tcpdump port "port"`

