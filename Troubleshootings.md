## There is a problem with starting system using `docker compose up -d`
* please check proper logs using command `docker logs -ft system_service` (example for system_service) for error messages
* please check that required ports 80 and 8080 are not occupied by another services
_You can change port mapping in docker-compose.yml_

## The workplace is still showing up as red, but should be green or orange
* please check for connectivity with device using ping to proper IP address
* please check for errors in logs of socket_service using `docker logs -ft socket_service`
