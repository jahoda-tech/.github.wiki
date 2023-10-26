# Installation

## Server
* obtain docker-compose.yml file from your provider
* create directory xmost and save that file here
* navigate into this directory and run `docker compose up -d`
* according to the speed of internet you should see something like this
```
[+] Building 0.0s (0/0)                                     docker-container:recursing_yonath
[+] Running 8/8
 ✔ Network xmost_system         Created                                                  0.8s 
 ✔ Container database           Started                                                  0.9s 
 ✔ Container tools_adminer      Started                                                  1.0s 
 ✔ Container system_webservice  Started                                                  1.1s 
 ✔ Container system_service     Started                                                  1.1s 
 ✔ Container state_service      Started                                                  1.2s 
 ✔ Container alarm_service      Started                                                  1.2s 
 ✔ Container socket_service     Started                                                  1.4s 

```
* check the system running using `docker stats`, you should see something like this
```
CONTAINER ID   NAME                CPU %     MEM USAGE / LIMIT     MEM %     NET I/O           BLOCK I/O         PIDS
481fb80b6c3a   state_service       0.00%     24.96MiB / 7.667GiB   0.32%     10.3MB / 6.03MB   0B / 0B           17
490c8a710759   system_webservice   0.00%     53.99MiB / 7.667GiB   0.69%     9.7MB / 1.33MB    0B / 0B           16
90b71e0c71b4   alarm_service       0.00%     19.56MiB / 7.667GiB   0.25%     227kB / 165kB     0B / 0B           16
cca220601a9d   system_service      0.00%     19.23MiB / 7.667GiB   0.24%     535kB / 487kB     0B / 0B           11
f2cda2bd38d6   socket_service      0.00%     16.56MiB / 7.667GiB   0.21%     437kB / 328kB     0B / 0B           15
03c6b604dced   database            0.03%     173.3MiB / 7.667GiB   2.21%     8.34MB / 21.2MB   19.9MB / 42.7MB   11
4c1600da24b7   tools_adminer       0.01%     7.348MiB / 7.667GiB   0.09%     1.81kB / 0B       0B / 0B           1
```
* open up your web browser and open [http://localhost/](http://localhost/)

> The system is installed with one predefined workplace and device as default.


## Devices
* install devices, plug in network cable and check connectivity using ping, the device should respond