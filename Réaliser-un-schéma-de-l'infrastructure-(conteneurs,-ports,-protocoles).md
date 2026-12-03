## Schéma de l'infrastructure Docker :

<img width="700" height="447" alt="Architecture LIN3-Docker" src="https://github.com/user-attachments/assets/eb9dd0e9-5656-43e3-9377-1b35af56b9f1" />

Le client envoie ses requêtes HTTP sur le port 80 vers Nginx, qui sert de passerelle d'API. Nginx redirige chaque requête vers le microservice Spring Boot correspondant à sa méthode (GET, POST, PUT ou DELETE) sur le port 8080. Les quatre microservices communiquent avec la même base MySQL 8.0 via JDBC (port 3306). Les données de MySQL sont stockées dans un volume Docker persistant (/var/lib/mysql). Tous ces composants s'exécutent dans Docker, sur un réseau bridge backend.

_[Spring Boot est un framework applicatif open source pour créer des applications Java d'entreprise. Conçu pour aider les équipes à démarrer rapidement.](https://www.oracle.com/fr/database/spring-boot/#spring-boot-explained)_