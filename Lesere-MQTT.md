Integrasjonen kan motta målermeldinger fra MQTT som både binære DLMS meldinger eller ASCII P1 meldinger. Hvis det er DLMS meldinger kan det være hele HDLC-frame (både med og uten flag-sequence) slik de sendes fra måler, eller bare selve målerdatane fra innholdet av HDLC-frame.

# Tibber Pulse
[Tibber Pulse](https://tibber.com/no/store/produkt/pulse) publiserer normalt meldinger fra målerens datastrøm til en MQTT-server i skyen. Man kan sette opp Tibber Pulse til å publisere til et topic på en lokal MQTT-server (f.eks Home Assistant Mosquitto broker Add-On), og sette denne integrasjonen opp til å lytte på disse meldingene. Merk at man da ikke får målingene i Tibber Appen, ettersom måligene ikke lenger sendes til Tibber sin MQTT-server. [ElWiz har en veiledning](https://github.com/iotux/ElWiz#oppsett-av-pulse) til å sette opp MQTT på Tibber Pulse. **Hvis din MQTT krever autentisering (er nå standard for Home Assistant Mosquitto broker Add-On) kan du legge inn brukernavn og passord i mqtt_url feltet på formen `username:password@host`**

Hvis du bestemmer deg for å kjøpe en Tibber Pulse for å benytte med denne integrasjonen er det fint om du benytter denne [invitasjonen](https://tibber.com/no/invite/230c1af6) med vervekode `230c1af6`. I skrivende stund gir invitasjonen 500 kr til bruk i nettbutikken hvor du kan kjøpe Tibber Pulse hvis du blir kunde hos dem. Det er selvsagt ingen garanti for at Tibber ikke kommer med firmware endringer som gjør noe med muligheten for å sette opp lokal MQTT.

Tibber Pulse finnes i to varianter (P1/RJ12 og HAN/RJ45) i Sverige avhengig av hvilken måler den skal tilkobles.

# AmsToMqttBridge og amsleser.no
[AmsToMqttBridge](https://github.com/gskjold/AmsToMqttBridge) som benyttes av [amsleser.no](https://amsleser.no) støttes fra release [v2.1](https://github.com/gskjold/AmsToMqttBridge/releases/tag/v2.1.0). Leseren fra [amsleser.no](amsleser.no) krever verken batteri eller strømforsyning. Leseren må settes opp til å publisere "rådata" ("Raw data (bytes)" til MQTT. 

# energyintelligence.se P1 elmätaravläsare
energyintelligence.se leverer flere typer svenske [P1 lesere](https://energyintelligence.se/shop/product-category/p1-han-readers). Både byggesett og komplette lesere. 

![image](https://energyintelligence.se/shop/wp-content/uploads/2022/01/EnergyReader1_1-324x324.jpg)
![image](https://energyintelligence.se/shop/wp-content/uploads/2022/01/EnergyReaderEth1-1-324x324.jpg)


Disse leserne videresender både hele meldingen og enkeltverdier til ulike MQTT topic. Topic som skal benyttes er esp32_SERIENR/raw (ser SERIENR er enhetens serienummer).
