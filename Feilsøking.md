
# Logg
Det enkleste er å slå på feilsøkingslogging fra integrasjonen: Settings → Devices & services → AMS HAN meter → menyen → Enable debug logging (på norsk: Innstillinger → Enheter og tjenester). Fra versjon 2026.12.0 tar dette også med biblioteket `han`, som logger rammer og telegrammer det ikke kan lese. Når du slår loggingen av igjen (Disable debug logging), kan loggen lastes ned med Download. Se også https://www.home-assistant.io/docs/configuration/troubleshooting/

Man kan også endre loglevel til debug for integrasjonen (`custom_components.amshan: debug`) og biblioteket (`han: debug`). Se mer om hvordan her: https://www.home-assistant.io/integrations/logger/
Loggen finner man i filsystemet eller ved å gå til http://homeassistant.local:8123/config/logs og klikke på knappen "Load full Home Assistant log" helt nederst.

Logg level kan settes med en service i Developer Tools (http://homeassistant.local:8123/developer-tools/service). Velg "Go to yaml mode" og lim inn:
```yaml
service: logger.set_level
data:
  custom_components.amshan: debug
  han: debug
```

## Advarsel om Tibber Pulse «not fully understood»
Advarselen `Tibber Pulse envelope of … octets not fully understood: …` betyr at en pakket melding fra Tibber Pulse inneholdt noe integrasjonen ikke kjenner. Det kan skyldes ny fastvare i Pulse. Målermeldingene som kan leses, brukes fortsatt, og advarselen kommer bare én gang per oppstart av Home Assistant (senere tilfeller logges på debug-nivå). Meld gjerne fra i et [issue](https://github.com/toreamun/amshan-homeassistant/issues) med hele advarselen, Pulse-fastvaren og gjerne en debug-logg.


# Oppsett av serieport
Fra versjon 2026.12.4 gir oppsettet disse meldingene når serieporten ikke kan brukes:

| Melding | Betyr | Gjør dette |
| --- | --- | --- |
| Kunne ikke finne serieport | Enheten finnes ikke der Home Assistant kjører | Sjekk navnet under `/dev/serial/by-id/` og at adapteren er koblet til. Kjører Home Assistant i en container eller en virtuell maskin, må enheten først gis til den, se [USB-adapteren i Linux](Lesere-serieport-og-nettverk#usb-adapteren-i-linux) |
| Home Assistant har ikke tilgang til serieporten … | Porten finnes, men kan ikke åpnes | Se [USB-adapteren i Linux](Lesere-serieport-og-nettverk#usb-adapteren-i-linux) |
| Serieporten er i bruk av et annet program eller av en annen oppføring i denne integrasjonen … | Noe annet har porten | Stopp det andre programmet, eller fjern den andre oppføringen. Bare én kan lese fra porten |
| Serieporten er verken et enhetsnavn eller en URL av en type som støttes … | URL-en har en type som ikke støttes (f.eks. `hwgrep://`), er feilstavet, eller er skrevet som `vert:port` uten type | Bruk et enhetsnavn, eller `rfc2217://`, `socket://` eller `tcp://` foran `VERT:PORT` |
| Kunne ikke koble til, vennligst prøv igjen | Ingen svarte på adressen i `socket://`, `tcp://` eller `rfc2217://`, eller `rfc2217://` kan være brukt mot rå TCP i ser2net. For en lokal port: porten ble ikke ledig igjen etter at oppsettet prøvde den | Sjekk adresse og port, at ser2net kjører, at `accepter` i ser2net passer med URL-typen, og at ingen brannmur stopper tilkoblingen. For en lokal port: prøv igjen |
| Tidsavbrudd ved lesing av data | Porten ble åpnet, men integrasjonen fikk ikke lesbare data fra måleren i tide | Sjekk baud og paritet, koblingen til HAN-porten, og at `socket://` eller `tcp://` ikke er brukt mot RFC 2217 i ser2net (bruk `rfc2217://`, eller rå TCP med `network` i oppsettet) |
| Kunne ikke åpne serieport. Se logg for mer informasjon | Annen feil, f.eks. en innstilling porten ikke støtter | Se loggen til Home Assistant |
| Må være en baudrate fra 50 til 4000000 | Verdien er utenfor det oppsettet godtar | Bruk hastigheten måleren krever (HAN-porten bruker oftest 2400) |

# MQTT

Når MQTT benyttes er det [MQTT komponenten i Home Assistant](https://www.home-assistant.io/integrations/mqtt/) som benyttes. I konfigurasjonen av Home Assistant MQTT (http://homeassistant.local:8123/config/mqtt eller Configuration -> Integrations -> MQTT -> Configure) så er det mulig å se hva som blir sendt til et MQTT topic. Se  også https://www.home-assistant.io/docs/mqtt/testing/

![image](https://user-images.githubusercontent.com/12134766/154487381-5846a218-c233-478e-9fcf-59838d02288b.png)

For topic er # et wildcard. Hvis du bare skriver inn # vil du få alt som sendes til MQTT. Skriver du inn f.feks tibber/# vil du se alt som sendes til topic tibber og eventuelle under-topic.

Hvis du ikke ser noen data er det problemet oppkoblingen fra din leser til HA MQTT.

**Fra Home Assistant 2027.1: bare MQTT versjon 5.** I utviklingsversjonen som blir Home Assistant 2027.1, kobler MQTT-integrasjonen bare til megleren med MQTT versjon 5 ([core#195316](https://github.com/home-assistant/core/pull/195316)). Kan ikke megleren versjon 5, kobler ikke Home Assistant til, og det kommer en sak under Innstillinger → Reparasjoner: «Home Assistant only supports MQTT protocol version 5. Update your MQTT broker …». En oppføring av denne integrasjonen som bruker MQTT, viser da «MQTT er ikke tilgjengelig. Sjekk at MQTT-integrasjonen er satt opp og aktivert. Home Assistant prøver igjen». Det som må rettes, er megleren, ikke integrasjonen. Leseren, for eksempel Tibber Pulse, kan fortsatt publisere med en eldre versjon hvis megleren godtar den, fordi det bare er forbindelsen mellom Home Assistant og megleren som må bruke versjon 5.

# Oppføringer som forsvinner etter oppdatering

**Fra Home Assistant 2027.1:** har du to oppføringer for samme måler, med samme unike ID, beholder Home Assistant bare én av dem når det starter. De andre slettes, med enheter og entiteter. Først tas det en sikkerhetskopi i `.storage/core.config_entries.unique_id_collisions.<tid>.json`, og det kommer en sak under Reparasjoner ([core#191552](https://github.com/home-assistant/core/pull/191552)). Integrasjonen lager ikke slike par lenger, men en gammel installasjon kan ha dem. Sjekk før oppdateringen om samme måler står to ganger under integrasjonen, og slett den du ikke bruker.
