Integrasjonen er en egen integrasjon (custom integration), og den installeres fra markedsplassen i Home Assistant. Markedsplassen er bygd inn i Home Assistant fra versjon 2026.11 og har tatt over for HACS. Der får du også nye versjoner, under Innstillinger → Oppdateringer.

Integrasjonen krever Home Assistant 2026.11 eller nyere (fra versjon 2026.12.0).

[![Åpne Home Assistant og vis integrasjonen, klar til å installeres.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=toreamun&repository=amshan-homeassistant&category=integration)

### Installering fra markedsplassen

- Gå til Innstillinger → Marketplace. Den er bare for administratorer.
- Første gang viser markedsplassen en advarsel om at det du installerer, er laget av fellesskapet. Godta den.
- Søk etter «amshan», og åpne integrasjonen. Den heter «AMS HAN meter», eller «AmsHan» før versjon 2026.12.5.
- Velg «Installer». Bekreft versjonen med «Installer» igjen.
- Oppsettet åpnes når integrasjonen er installert. Lukker du det, legger du til integrasjonen senere under Innstillinger → Enheter og tjenester. Se [Konfigurering i Home Assistant](https://github.com/toreamun/amshan-homeassistant/wiki/Konfigurering-i-Home-Assistant).

Det trengs ingen omstart av Home Assistant første gang integrasjonen installeres. Ved oppdateringer ber Home Assistant om omstart under Innstillinger → System → Reparasjoner, og kan starte på nytt for deg der.

Hadde du integrasjonen fra HACS, ble den flyttet til markedsplassen av seg selv da Home Assistant ble oppdatert til 2026.11, og den får fortsatt oppdateringer.

### Installering uten markedsplassen

Bruk dette bare hvis du ikke vil bruke markedsplassen. Da får du ikke varsel om nye versjoner, og hver ny versjon må lastes ned på samme måte.

- Åpne en terminal med tilgang til konfigurasjonsmappen til Home Assistant, mappen med `configuration.yaml`. På Home Assistant OS kan du bruke appen «Terminal & SSH».
- Lag mappen `custom_components` hvis den ikke finnes, og gå inn i den.
- Last ned integrasjonen, pakk den ut i mappen `amshan`, og slett zip-fila:

```
wget -O amshan.zip https://github.com/toreamun/amshan-homeassistant/releases/latest/download/amshan.zip && unzip -o amshan.zip -d amshan && rm amshan.zip
```

- Start Home Assistant på nytt, og legg til integrasjonen under Innstillinger → Enheter og tjenester.

For å fjerne en slik installering sletter du mappen `custom_components/amshan` og starter Home Assistant på nytt.
