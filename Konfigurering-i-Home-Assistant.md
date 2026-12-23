Når integrasjonen er installert fra markedsplassen, åpnes oppsettet av seg selv. Ellers legger du den til som andre integrasjoner: Innstillinger → Enheter og tjenester → Legg til integrasjon, og søk etter «AMS HAN meter». Se [Nedlasting av integrasjonen](https://github.com/toreamun/amshan-homeassistant/wiki/Nedlasting-av-integrasjonen).

![image](https://user-images.githubusercontent.com/12134766/150140185-a595e7e4-3734-4215-aea6-308c94646387.png)

Velg type tilkobling:

![image](https://user-images.githubusercontent.com/12134766/150011471-424d58fb-efca-437d-9e3f-878fbfe0edc9.png)

# MQTT

For å kunne velge MQTT må du først ha satt opp MQTT-integrasjonen i Home Assistant. Ved oppsett av AMSHAN integrasjonen legger du inn MQTT topic som HAN-port adapter publiserer til. Ved bruk av Tibber Pulse er dette samme topic som er lagt inn for mqtt_topic i oppsett av Tibber Pulse. Hvis du har en adapter som publiserer de ulike listene som måleren sender til ulike topic kan du legge inn flere separert med komma.

Under oppsettet venter integrasjonen på en melding fra måleren for å finne produsent, målertype og målernummer. Noen målere (f.eks. Kaifa) sender først en kort liste uten målernummer; da venter integrasjonen opptil 12 sekunder ekstra på en liste med målernummeret (fra versjon 2026.12.1). P1-målere settes opp med det første telegrammet (fra versjon 2026.12.2). En måler som ikke sender målernummer, får ingen unik ID. Fra versjon 2026.12.4 kan den bare legges til på en serieport, en nettverksadresse eller et sett med MQTT topic som ingen annen oppføring bruker. I eldre versjoner kunne den legges til to ganger ved en feil.

# Serieport

Fra versjon 2026.12.5 finner oppsettet baudrate og paritet selv. Begge står på «Auto» under «Avansert», og oppsettet prøver 2400 med partall (E), ingen (N) og oddetall (O) paritet, så 115200 med ingen og 9600 med partall og ingen, til måleren kan leses. Det som virker, lagres i oppføringen. Du kan velge én av dem og la den andre stå på «Auto». Oppføringer som er satt opp før, beholder det de har lagret.

I versjon 2026.12.4 og eldre er standard ingen paritet (N). Noen enheter bruker partall (EVEN). Hvis du får problemer med tilkoblingen i en slik versjon, er pariteten den første innstillingen du bør prøve å endre, når du er sikker på at enhetsnavnet er riktig.

Når man benytter en USB enhet på Linux er det ofte lurt å benytte device-by-id enhetsnavn slik at enhetsnavnet ikke endrer seg. Da benytter man et enhetsnavn som starter med `/dev/serial/by-id/`. Du kan finne riktig navn i menyen for host (velg Supervisor -> System -> Host -> ... -> Maskinvare).
![image](https://user-images.githubusercontent.com/12134766/145182598-d3fa3e7b-2784-4f6a-9aed-b90c66de20fa.png)

Fra versjon 2026.12.4 godtar feltet for serieport `rfc2217://VERT:PORT` for en port som er delt med RFC 2217 (se [Fjerntilkoblet M-BUS-enhet](Fjerntilkoblet-MBUS-enhet)). Da settes baud, databiter, paritet og stoppbiter i Home Assistant. For rå TCP kan du bruke `socket://VERT:PORT` eller `tcp://VERT:PORT` i feltet, eller velge `network` i oppsettet; da settes baud og paritet i ser2net. Oppsettet godtar en baudrate fra 50 til 4000000.

**Ved oppgradering til versjon 2026.12.4 eller nyere:** URL-typene `hwgrep://` og `spy://` støttes ikke lenger. En oppføring som er satt opp med en slik URL, kobler ikke til: fjern den og sett opp måleren på nytt med det faktiske enhetsnavnet, på Linux helst navnet under `/dev/serial/by-id/`.

# Innstillinger

Innstillingene blir tilgjengelig etter at integrasjonen er koblet til måleren.

Det er mulig å benytte en skaleringsfaktor for strøm-, effekt- og energimålingene. Dette omtales også som K-faktor (korreksjonsfaktor). Dette gjelder f.eks for Aidon 6540 og 6550 som er strømtransformatormålere. Den riktige K-faktor kan du få opplyst av ditt nettselskap. Man kan benytte desimaltall, slik at målingene både kan skaleres opp og ned (0.5 gir f.eks en halvering, og 2 gir en dobling). Fra versjon 2026.12.0 gjelder skaleringsfaktoren også P1-verdier som måleren sender i W, Wh, VA eller VAh.

Man kan også forsøke å regne det ut K-faktor selv hvis man har tilgang til informasjon til transformatoren. Eksempel: Transformatoren på bildet viser A 200 / 5. Dette gir en skaleringsfaktor på 200 / 5 = 40. Legg da inn 40 i instillingene for skaleringsfaktor, og de aktuelle målingene fra måleren din vil bli multiplisert med 40.  ![image](https://user-images.githubusercontent.com/25711055/195438560-5285f71c-37a6-4f5c-9185-fb4d07492c81.jpg)

**Kamstrup-målere, fra versjon 2026.12.6:** Kamstrup-målere med den norske lista sender energitellerne uten oppløsning. Integrasjonen leser dem i 10 Wh, som gir to desimaler i kWh på displayet. Noen målere, mange i Sverige, er satt opp med tre desimaler og sender i Wh. Da ble energien vist 10 ganger for høy. Ingenting i dataene fra måleren skiller de to, så du velger «To desimaler» eller «Tre desimaler» etter det displayet viser. Oppsettet spør når det finner en slik måler, og valget finnes også i innstillingene, for oppføringer som er satt opp før. I Sverige kommer i tillegg et spørsmål under Innstillinger → Reparasjoner. Endrer du valget etter at det finnes energistatistikk, får statistikken et hopp, som rettes under Innstillinger → Verktøy → Statistikk. Andre målere, og P1 fra Kamstrup, berøres ikke.

# Home Assistant Energy

Når integrasjonen er lagt til, kan du koble energisensorene til energipanelet i Home Assistant.

**Norske målere, fra versjon 2026.12.3:** bruk helst sensorene for løpende energi (`sensor.<produsent>_active_energy_import_estimated`, og `…_export_estimated` hvis du produserer strøm). Måleren sender energitelleren bare én gang i timen, så med timesmålingene havner forbruket i timen etter og får prisen for den timen. README beskriver [forskjellen på sensorene](https://github.com/toreamun/amshan-homeassistant#hvilken-sensor-i-energipanelet) og [hvordan de kobles til](https://github.com/toreamun/amshan-homeassistant#koble-til-energipanelet). Bruk ikke begge samtidig, da telles forbruket to ganger.

**Med timesmålingene:** dette gjør man i Configuration -> Energy. Sensoren for eksport er selvsagt bare aktuell hvis du produserer strøm. Merk at måleren bare sender de aktuelle målingene hver time, og rett etter at integrasjonen er satt opp og frem til neste hele time vil sensorene ha verdi "unknown".

![image](https://user-images.githubusercontent.com/12134766/150300644-ac0c9916-ab25-47c5-a30a-bcf8b8c19aff.png)