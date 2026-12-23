Integrasjonen kan motta målermeldinger fra MQTT som både binære DLMS meldinger eller ASCII P1 meldinger. Hvis det er DLMS meldinger kan det være hele HDLC-frame (både med og uten flag-sequence) slik de sendes fra måler, eller bare selve målerdatane fra innholdet av HDLC-frame.

Fra Tibber Pulse leses også meldinger der flere målermeldinger er pakket sammen, se under.

# Tibber Pulse
[Tibber Pulse](https://tibber.com/no/store/produkt/pulse) publiserer normalt meldinger fra målerens datastrøm til en MQTT-server i skyen. Man kan sette opp Tibber Pulse til å publisere til et emne på en lokal MQTT-server (f.eks. appen Mosquitto broker i Home Assistant), og sette denne integrasjonen opp til å lytte på disse meldingene. Merk at man da ikke får målingene i Tibber Appen, ettersom målingene ikke lenger sendes til Tibber sin MQTT-server. Tibber Pulse finnes i to varianter (P1/RJ12 og HAN/RJ45) i Sverige avhengig av hvilken måler den skal tilkobles.

Hvis du bestemmer deg for å kjøpe en Tibber Pulse for å benytte med denne integrasjonen er det fint om du benytter denne [invitasjonen](https://tibber.com/no/invite/230c1af6) med vervekode `230c1af6`. Det er selvsagt ingen garanti for at Tibber ikke kommer med firmware endringer som gjør noe med muligheten for å sette opp lokal MQTT.

For å sende til din egen MQTT-server må Pulse settes i aksesspunktmodus:

- Koble Pulse til USB-strøm (datamaskin/powerbank/lader)
- Hold inne den lille reset-knappen på siden med noe tynt (f.eks en binders) til den begynner å blinke hurtig
- Finn Pulse sitt Wifi-aksesspunkt og koble deg til med passordet som står i fet skrift på baksiden av Pulse. Gå så til [http://10.133.70.1/](http://10.133.70.1/).
- Legg inn detaljer om ditt lokale Wifi og din MQTT:
  - `ssid`: navn på ditt lokale Wifi
  - `psk`: passordet til ditt lokale Wifi
  - `mqtt_url`: adressen til din mqtt på formen `username:password@host` (f.eks myusername:hemmelig@192.168.1.200), eller bare `host` (f.eks 192.168.1.200) hvis din MQTT ikke benytter autentisering.
  - `mqtt_port`: MQTT TCP/IP port for din MQTT-server. Denne er normalt 1883.
  - `mqtt_topic`: dette er topic som Pulse publiserer til. Legg f.eks pulse/publish. Noter deg hva du legger inn. **Dette er topic du skal benytte når du setter opp integrasjonen**.
  - `mqtt_topic_sub`: dette er topic som Pulse lytter til. Dette benyttes **ikke** av integrasjonen, men legg inn noe (f.eks. pulse/subscribe). Dette emnet må **ikke** være det samme som `mqtt_topic`, og bør være et emne hvor det ikke sendes meldinger. Det kan være lurt å unngå wildcard (#) topic.
  - `ca_cert/certificate/private_key`: la dette stå tomt hvis du ikke har et avansert MQTT oppsett med SSL og sertifikatautentisering. I så tilfelle vet du nok også hva du skal legge inn her.
  - `update_url`: her må det stå en adresse. Legg inn en dummyadresse, f.eks http://1.1.1.1 (**http:// er påkrevd**). Feltet finnes ikke i nyere fastvare.
  - Klikk på "Send" for å lagre endringene i Pulse. Last inn siden på nytt for å verifisere at endringen er lagret. Trykk så på "Apply" for at Pulse skal koble seg opp mot ditt Wifi nettverk og MQTT server. Etter noen sekunder bør Pulse begynne å lyse blått, og du kan gå videre og [konfigurere integrasjonen](Konfigurering-i-Home-Assistant). Konstant grønt lys betyr at Pulse er i aksesspunktmodus, mens konstant blått lys betyr at Pulse er koblet opp mot ditt lokale Wifi-aksesspunkt og kan koble til MQTT serveren. Se [beskrivelse av Pulse fargekoder her](https://support.tibber.com/nb/articles/4605625-har-du-problemer-med-a-koble-pulse-til-tibber-appen).


## Pakkede meldinger fra Pulse

Pulse kan samle målermeldingene i omtrent ti sekunder og sende dem samlet i én pakket MQTT-melding, i stedet for én målermelding per MQTT-melding. Vi har sett dette både på HAN- og P1-varianten. Etter oppstart sender Pulse vanligvis én målermelding om gangen i noen minutter før den begynner å pakke.

Integrasjonen pakker dem ut, både fra HAN-varianten (RJ45, norske og svenske DLMS-målere) og fra P1-varianten (RJ12, svenske P1-målere), der telegrammene i tillegg er komprimert.

Pulse sender også statusmeldinger og tekst (f.eks. `Debug: …`) på samme topic. Disse gir ingen målerverdier.

Formatet er ikke dokumentert av Tibber, og ny fastvare kan endre det. Hvis loggen viser en advarsel som starter med `Tibber Pulse envelope of … octets not fully understood`, brukes det som kan leses, men vi vil gjerne at du [melder fra](https://github.com/toreamun/amshan-homeassistant/issues) med Pulse-fastvaren. Se [Logg og diagnostikk](Feilsøking#logg-og-diagnostikk) om hva du bør dele.

# AmsToMqttBridge og amsleser.no
[AmsToMqttBridge](https://github.com/gskjold/AmsToMqttBridge) som benyttes av [amsleser.no](https://amsleser.no) støttes fra release [v2.1.0](https://github.com/gskjold/AmsToMqttBridge/releases/tag/v2.1.0). Leseren fra [amsleser.no](https://amsleser.no) krever verken batteri eller strømforsyning. Leseren må settes opp til å publisere rådata («Raw data (bytes)») til MQTT. Sender den JSON, kan integrasjonen ikke lese den.

# energyintelligence.se P1 elmätaravläsare
energyintelligence.se leverer flere typer svenske [P1 lesere](https://energyintelligence.se/shop/product-category/p1-han-readers). Både byggesett og komplette lesere. 

![image](https://energyintelligence.se/shop/wp-content/uploads/2022/01/EnergyReader1_1-324x324.jpg)
![image](https://energyintelligence.se/shop/wp-content/uploads/2022/01/EnergyReaderEth1-1-324x324.jpg)


Disse leserne videresender både hele meldingen og enkeltverdier til ulike MQTT-emner. Emnet som skal brukes, er `esp32_SERIENR/raw`, der SERIENR er enhetens serienummer.
