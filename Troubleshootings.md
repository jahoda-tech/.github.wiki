## There is a problem with starting system using `docker compose up -d`
* please check proper logs using command `docker logs -ft system_service` (example for system_service) for error messages
* please check that required ports 80 and 8080 are not occupied by another services
_You can change port mapping in docker-compose.yml_

## The workplace is still showing up as red, but should be green or orange
* please check for connectivity with device using ping to proper IP address
* please check for errors in logs of socket_service using `docker logs -ft socket_service`


## Dummy monitor

`sudo apt install xserver-xorg-video-dummy`
`sudo nano /etc/X11/xorg.conf`

```
Section "Device"
    Identifier "DummyDevice"
    Driver "dummy"
    VideoRam 256000
EndSection

Section "Screen"
    Identifier "DummyScreen"
    Device "DummyDevice"
    Monitor "DummyMonitor"
    DefaultDepth 24
    SubSection "Display"
        Depth 24
        Modes "1920x1080_60.0"
    EndSubSection
EndSection

Section "Monitor"
    Identifier "DummyMonitor"
    HorizSync 30-70
    VertRefresh 50-75
    ModeLine "1920x1080" 148.50 1920 2448 2492 2640 1080 1084 1089 1125 +Hsync +Vsync
EndSection
```

## Remote keyboard settings

`sudo nano /etc/default/keyboard`<br>
XKBLAYOUT=“us“ ==> XKBLAYOUT=“cz“<br>
![image002](https://github.com/jahoda-tech/.github/assets/45359845/95116dae-1d0e-4729-8da3-7700a9b24d76)
