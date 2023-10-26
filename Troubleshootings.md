## There is a problem with starting system using `docker compose up -d`
* please check proper logs using command `docker logs -ft system_service` (example for system_service) for error messages
* please check that required ports 80 and 8080 are not occupied by another services
_You can change port mapping in docker-compose.yml_