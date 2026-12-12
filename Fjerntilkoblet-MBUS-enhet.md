Du kan koble til en nettverkstilkoblet M-BUS-enhet ved å velge nettverk ved oppsett.
Hvis enheten din er tilkoblet noe som kjører Linux, er [ser2net](https://github.com/cminyard/ser2net) et godt valg. Hvis du har laget en leser kan [ESP-LINK](https://github.com/jeelabs/esp-link) eller [Stream server for ESPHome](https://github.com/oxan/esphome-stream-server) være aktuelt. 

# ser2net
Bruk **rå TCP** i ser2net (`accepter: tcp,PORT`). Integrasjonen støtter ikke RFC 2217 (`accepter: telnet(rfc2217),tcp,PORT`). Med rå TCP sendes bare dataene, så baud og paritet stilles inn i ser2net og ikke i Home Assistant. Velg `network` når du setter opp integrasjonen, og oppgi adressen til maskinen med ser2net og porten.

Denne konfigurasjonen for ser2net 4 (`/etc/ser2net.yaml`) gjør en M-BUS-enhet med 2400 baud, partall (even) paritet, 8 databit og én stoppbit tilgjengelig på TCP-port 3001:

```
connection: &han
   accepter: tcp,3001
   enable: on
   options:
      kickolduser: true
   connector: serialdev,/dev/serial/by-id/usb-DITT-ADAPTERNAVN,2400e81,local
```

Bytt ut `usb-DITT-ADAPTERNAVN` med navnet adapteren har under `/dev/serial/by-id/` (`ls /dev/serial/by-id/`). Se [Lesere via serieport og nettverk](Lesere-serieport-og-nettverk#usb-adapteren-i-linux) om hvorfor.

Eldre versjoner av ser2net bruker `/etc/ser2net.conf`. Tilsvarende linje der:
`3001:raw:600:/dev/serial/by-id/usb-DITT-ADAPTERNAVN:2400 8DATABITS EVEN 1STOPBIT`

## Når forbindelsen brytes
- **ser2net startes på nytt:** integrasjonen merker at forbindelsen er lukket, og kobler til igjen av seg selv etter noen sekunder.
- **Maskinen med ser2net startes på nytt eller mister strøm eller nett:** da blir forbindelsen ikke alltid lukket. Fra versjon 2026.12.3 merker integrasjonen at det ikke kommer data. Sensorene blir utilgjengelige når det ikke har kommet data på en stund, ut fra hvor ofte måleren sender (mellom 30 sekunder og 10 minutter), og forbindelsen kobles fra og til igjen. Er maskinen fortsatt borte, prøver integrasjonen igjen litt senere, og kobler til så snart den er tilbake ([#42](https://github.com/toreamun/amshan-homeassistant/issues/42)). Med eldre versjoner må integrasjonen lastes inn på nytt fra integrasjonssiden i Home Assistant.
- **`kickolduser: true`** gjør at en ny tilkobling tar over når porten allerede er i bruk. ser2net godtar som standard bare én tilkobling per port. Startes Home Assistant på nytt mens ser2net ennå ikke har merket at den gamle forbindelsen er borte, blir den nye tilkoblingen ellers avvist til ser2net gir slipp på den gamle.

## Flere lesere av samme måler
Bare ett program bør lese direkte fra serieporten (se [README](https://github.com/toreamun/amshan-homeassistant#serieport)). Skal flere programmer ha dataene fra måleren, kan ser2net dele dem ut: med `max-connections` får hver tilkobling hele datastrømmen.

```
   options:
      kickolduser: true
      max-connections: 2
```

Merk at én tilkobling som slutter å ta imot data, holder igjen alle de andre. Vi har ikke prøvd dette selv; rapporter gjerne erfaringer.
