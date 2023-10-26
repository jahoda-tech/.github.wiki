# Installation
* obtain docker-compose.yml file from your provider
* create directory xmost and save that file here
* navigate into this directory and run `docker compose up -d`
* according to the speed of internet you should see something like this
```
[+] Building 0.0s (0/0)                                                  docker-container:recursing_yonath
[+] Running 8/8
 ✔ Network xmost_system         Created                                                               0.8s 
 ✔ Container database           Started                                                               0.9s 
 ✔ Container tools_adminer      Started                                                               1.0s 
 ✔ Container system_webservice  Started                                                               1.1s 
 ✔ Container system_service     Started                                                               1.1s 
 ✔ Container state_service      Started                                                               1.2s 
 ✔ Container alarm_service      Started                                                               1.2s 
 ✔ Container socket_service     Started                                                               1.4s 

```
