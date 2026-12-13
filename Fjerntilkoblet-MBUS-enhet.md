Du kan koble til en nettverkstilkoblet M-BUS-enhet ved å velge nettverk ved oppsett.
Hvis enheten din er tilkoblet noe som kjører Linux, er [ser2net](https://github.com/cminyard/ser2net) et godt valg. Har du laget en leser med ESPHome, se [ESPHome](#esphome) under. [ESP-LINK](https://github.com/jeelabs/esp-link) kan også være aktuelt.

# ser2net
Det enkleste er **rå TCP** i ser2net (`accepter: tcp,PORT`). Da sendes bare dataene, så baud og paritet stilles inn i ser2net og ikke i Home Assistant. Velg `network` når du setter opp integrasjonen, og oppgi adressen til maskinen med ser2net og porten.

Fra versjon 2026.12.4b0 (beta) virker også **RFC 2217** (`accepter: telnet(rfc2217),tcp,PORT`). Velg da `serial` i oppsettet og skriv `rfc2217://VERT:PORT` i feltet for serieport. Baud, databiter, paritet og stoppbiter settes i Home Assistant og sendes til ser2net. Eldre versjoner støtter ikke RFC 2217.

URL-typen må passe med oppsettet i ser2net. `rfc2217://` mot rå TCP (`accepter: tcp,PORT`) kan gi «Kunne ikke koble til» etter noen sekunder, og `socket://` eller `tcp://` mot RFC 2217 kan gi «Tidsavbrudd ved lesing av data». Får du en av dem, sjekk `accepter`-linja i ser2net.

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

# ESPHome
Med en ESP32 og en M-BUS-til-TTL-adapter kan [ESPHome](https://esphome.io/) gjøre HAN-porten tilgjengelig over nettverket. Fra ESPHome 2026.10 er komponenten [UART TCP](https://esphome.io/components/uart_tcp/) (`uart_tcp`) innebygd. Den gir en rå TCP-port, slik ser2net gjør. Baud, paritet og stoppbit stilles inn på `uart:`. Velg `network` når du setter opp integrasjonen, og oppgi adressen til ESP-en og porten.

Denne konfigurasjonen gjør en M-BUS-enhet med 2400 baud, partall (even) paritet, 8 databit og én stoppbit tilgjengelig på TCP-port 3001:

```yaml
uart:
  id: han_uart
  rx_pin: GPIO16  # pinnen adapteren er koblet til
  baud_rate: 2400
  data_bits: 8
  parity: EVEN
  stop_bits: 1

uart_tcp:
  - uart_id: han_uart
    role: server
    port: 3001
```

- UART TCP tar én tilkobling om gangen. En ny tilkobling slippes inn først når den gamle er lukket.
- Fra versjon 2026.12.3 merker integrasjonen at det ikke kommer data, for eksempel når ESP-en starter på nytt, og kobler til igjen av seg selv (se [Når forbindelsen brytes](#når-forbindelsen-brytes)).
- Med eldre ESPHome kan du bruke den eksterne komponenten [Stream server for ESPHome](https://github.com/oxan/esphome-stream-server). Den gir også en rå TCP-port (6638 som standard).
- ESPHome har også [serial proxy](https://esphome.io/components/serial_proxy/) (`serial_proxy`), som Home Assistant fra 2026.5 viser som en vanlig serieport. Den kan ikke brukes med integrasjonen ennå.

Vi har ikke prøvd dette med en ESP selv; rapporter gjerne erfaringer.
