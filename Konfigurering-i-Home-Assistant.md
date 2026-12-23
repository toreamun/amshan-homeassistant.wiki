Når integrasjonen er installert fra markedsplassen, åpnes oppsettet av seg selv. Ellers: Innstillinger → Enheter og tjenester → Legg til integrasjon, og søk etter «AMS HAN meter». Se også [Nedlasting av integrasjonen](Nedlasting-av-integrasjonen).

Velg hvordan måleren er koblet til: «USB-adapter eller serieport», «Nettverk (TCP)» eller «MQTT».

Oppsettet venter så på en melding fra måleren for å finne produsent, type og måler-ID. Noen målere, som Kaifa, sender først en kort liste uten måler-ID; oppsettet venter da opptil 12 sekunder til. Kommer det ikke data som kan leses, se [Feilsøking](Feilsøking).

En måler som ikke sender måler-ID, får ingen unik ID. Den kan bare legges til på en tilkobling som ingen annen oppføring bruker.

# Serieport

Velg porten i lista. Den viser også en ESPHome-serieproxy. På Linux bør du bruke navnet under `/dev/serial/by-id/`, fordi det er det samme når adapteren kobles til på nytt. Se [USB-adapteren i Linux](Lesere-serieport-og-nettverk#usb-adapteren-i-linux).

Baudrate og paritet står på «Auto» under «Avansert». Oppsettet prøver da 2400 med partall (E), ingen (N) og oddetall (O) paritet, 115200 med ingen og 9600 med partall og ingen, til måleren kan leses, og lagrer det som virket. Du kan velge én av dem og la den andre stå på «Auto».

En port på en annen maskin kan skrives som `rfc2217://VERT:PORT` (RFC 2217: baud og paritet settes i Home Assistant), eller som `socket://VERT:PORT` eller `tcp://VERT:PORT` (rå TCP: baud og paritet settes i enheten). Se [Fjerntilkoblet M-BUS-enhet](Fjerntilkoblet-MBUS-enhet).

# Nettverk (TCP)

Skriv inn vertsnavnet eller IP-adressen og porten til enheten som deler HAN-porten, for eksempel ser2net eller ESPHome. Baud og paritet stilles inn i enheten. Se [Fjerntilkoblet M-BUS-enhet](Fjerntilkoblet-MBUS-enhet).

# MQTT

MQTT-integrasjonen i Home Assistant må være satt opp først. Skriv inn emnet leseren publiserer til; for Tibber Pulse er det emnet som er satt opp i Pulse. Sender leseren listene til ulike emner, legger du inn ett emne i hvert felt. Se [Lesere MQTT](Lesere-MQTT).

# Endre tilkoblingen

Velg «Rekonfigurer» i menyen (⋮) på oppføringen for å bytte port, adresse eller emne uten å miste historikken. Oppsettet leser måleren igjen og sjekker at det er samme måler.

# Innstillinger

Velg «Konfigurer» på oppføringen.

**Forhold for strømtransformator (skaleringsfaktor):** bare for målere som er koblet via strømtransformator, som Aidon 6540 og 6550. Noen slike målere sender verdiene uten forholdet. Skriv da inn forholdet som står på transformatoren: skiltet under viser 200/5 A, så skriv 40. Nettselskapet kan også opplyse det. Gjelder strøm, effekt og energi. Endres det etter at det finnes energistatistikk, får statistikken et sprang, som rettes under Innstillinger → Verktøy → Statistikk.

![Merkeskiltet på en strømtransformator, med 200/5 A.](https://user-images.githubusercontent.com/25711055/195438560-5285f71c-37a6-4f5c-9185-fb4d07492c81.jpg)

**Desimaler for energien på displayet (Kamstrup):** Kamstrup-målere med den norske lista sender energitellerne uten oppløsning. Integrasjonen leser dem i 10 Wh, som gir to desimaler i kWh på displayet. Noen målere, mange i Sverige, er satt opp med tre desimaler og sender i Wh. Ingenting i dataene skiller de to, så velg det displayet viser. Oppsettet spør når det finner en slik måler. Endres valget etter at det finnes energistatistikk, får statistikken et sprang, som rettes under Innstillinger → Verktøy → Statistikk. Andre målere, og P1 fra Kamstrup, berøres ikke.

# Energipanelet

Hvilke sensorer som passer i energipanelet, og hvordan de kobles til, står i [README](https://github.com/toreamun/amshan-homeassistant#hvilken-sensor-i-energipanelet). Kort sagt: bruk de løpende energisensorene for norske målere, og bruk ikke både timesensoren og den løpende sensoren for samme retning, for da telles forbruket to ganger.
