Du kan koble til en nettverkstilkoblet M-BUS-enhet ved å velge nettverk ved oppsett.
Hvis enheten din er tilkoblet noe som kjører Linux, er [ser2net](https://github.com/cminyard/ser2net) et godt valg. Hvis du har laget en leser kan [ESP-LINK](https://github.com/jeelabs/esp-link) eller [Stream server for ESPHome](https://github.com/oxan/esphome-stream-server) være aktuelt. 

# ser2net
Denne [ser2net](https://github.com/cminyard/ser2net) konfigurasjonen (/etc/ser2net.conf) gjør en 2400 baud, even paritet, 8 data bit, en stop bit USB-serieport M-BUS-enhet tilgjengelig på TCP/IP port 3001:
`3001:raw:600:/dev/ttyUSB0:2400 8DATABITS EVEN 1STOPBIT`

Tilsvarende for [ser2net](https://github.com/cminyard/ser2net) yaml konfigurasjon hvit det er det som benyttes (/etc/ser2net.yaml):

```
connection: &han
   accepter: tcp,3001
   enable: on
   options:
      kickolduser: true
   connector: serialdev,/dev/ttyUSB0,2400e81,local
```