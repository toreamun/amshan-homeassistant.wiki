Start med meldingen du ser. Hjelper ikke tiltaket, se [Logg og diagnostikk](#logg-og-diagnostikk) nederst.

# Meldinger i oppsettet

| Melding | Betyr | Gjør dette |
| --- | --- | --- |
| Fikk ingen data fra måleren som kunne leses … | Det kom ingen målerdata som kunne leses i tide | Sjekk at leseren sitter i HAN-porten, og at nettselskapet har åpnet porten (det må bestilles hos noen). Nettverk: sjekk enheten i andre enden, og med ser2net at URL-typen passer med `accepter`. MQTT: sjekk emnet, og at leseren sender rådata, ikke JSON ([se under](#mqtt)) |
| Det kom data, men de kunne ikke leses … | Som regel feil baudrate eller paritet | Serieport: velg baudrate og paritet under «Avansert» hvis «Auto» ikke fant dem. Nettverk: sjekk innstillingene i enheten, for eksempel ser2net, og at den sender rådata. Med OSS-brikken, se [#48](https://github.com/toreamun/amshan-homeassistant/issues/48) |
| Fant ikke serieporten … | Enheten finnes ikke der Home Assistant kjører | Sjekk at adapteren er koblet til, og velg den i lista. Kjører Home Assistant i en container eller virtuell maskin, må enheten gis til den, se [USB-adapteren i Linux](Lesere-serieport-og-nettverk#usb-adapteren-i-linux) |
| Home Assistant har ikke tilgang til serieporten … | Porten finnes, men kan ikke åpnes | Se [USB-adapteren i Linux](Lesere-serieport-og-nettverk#usb-adapteren-i-linux) |
| Serieporten er i bruk av et annet program eller av en annen oppføring … | Noe annet har porten | Legger du til en måler som allerede er satt opp, trenger du ikke gjøre noe. Ellers: stopp det andre programmet, eller slett eller deaktiver den andre oppføringen. Bare én kan lese fra porten |
| Serieporten er verken et enhetsnavn eller en URL av en type som støttes … | Feilstavet, skrevet som `vert:port` uten type, eller en type som ikke støttes, som `hwgrep://` | Velg porten i lista, eller skriv `rfc2217://`, `socket://` eller `tcp://` foran `VERT:PORT` |
| Kunne ikke koble til … | Tilkoblingen kunne ikke opprettes | Sjekk adresse og port, at enheten er på, at ikke et annet program er koblet til den, og at ingen brannmur stopper tilkoblingen. Med ser2net: se [Fjerntilkoblet M-BUS-enhet](Fjerntilkoblet-MBUS-enhet#ser2net) om `accepter` og URL-typen |
| Fikk ikke kontakt innen 10 sekunder … | Adressen svarte ikke i tide | Sjekk at enheten er på og kan nås fra Home Assistant |
| Fant ikke verten … | Home Assistant fant ikke vertsnavnet | Sjekk navnet, eller bruk IP-adressen |
| Måleren ble lest, men serieporten ble ikke frigitt i tide … | Porten var ikke ledig igjen etter at oppsettet leste måleren | Prøv igjen om litt |
| Sjekk at MQTT-integrasjonen er satt opp og aktivert … | MQTT-integrasjonen mangler eller er av | Sett opp [MQTT-integrasjonen](https://www.home-assistant.io/integrations/mqtt/) først |
| Kunne ikke åpne serieporten. Se loggen … | En annen feil, for eksempel en innstilling porten ikke støtter | Se [loggen](#logg-og-diagnostikk) |

# Sensorene blir utilgjengelige

Sensorene blir utilgjengelige når det ikke har kommet data som kan leses på en stund, ut fra hvor ofte måleren sender (mellom 30 sekunder og 10 minutter), og tilgjengelige igjen med neste melding. En nettverkstilkobling lukkes og åpnes på nytt av seg selv. Kommer de ikke tilbake, sjekk leseren og forbindelsen til den. For nettverk, se [Når forbindelsen brytes](Fjerntilkoblet-MBUS-enhet#når-forbindelsen-brytes).

# MQTT

Se hva leseren sender: gå til MQTT-integrasjonen under Innstillinger → Enheter og tjenester, velg «Konfigurer», skriv emnet under «Lytt til et emne», og velg «Begynn å lytte». `#` er et jokertegn: `tibber/#` viser alt under `tibber`. Bruk det bare til å lete; i oppsettet skal det konkrete emnet stå. Se også [Testing your setup](https://www.home-assistant.io/docs/mqtt/testing/).

Ser du ingenting, sjekk at du lytter på emnet leseren publiserer til, og at leseren er koblet til samme megler som Home Assistant. Ser du JSON med ferdige verdier, sender leseren ikke rådata; se [Lesere MQTT](Lesere-MQTT) for hva leseren må stilles inn til.

## Advarsel om Tibber Pulse «not fully understood»
Advarselen `Tibber Pulse envelope of … octets not fully understood: …` betyr at en pakket melding fra Pulse inneholdt noe integrasjonen ikke kjenner, for eksempel etter ny fastvare. Meldingene som kan leses, brukes fortsatt, og advarselen kommer én gang per oppstart. Meld gjerne fra i et [issue](https://github.com/toreamun/amshan-homeassistant/issues) med hele advarselen og Pulse-fastvaren.

# Home Assistant 2027.1

**Bare MQTT versjon 5.** I utviklingsversjonen som blir Home Assistant 2027.1, kobler MQTT-integrasjonen bare til megleren med MQTT versjon 5 ([core#195316](https://github.com/home-assistant/core/pull/195316)). Kan ikke megleren versjon 5, kommer det en sak under Innstillinger → Reparasjoner, og oppføringer som bruker MQTT, viser «MQTT er ikke tilgjengelig». Det er megleren som må oppdateres. Leseren, for eksempel Tibber Pulse, kan fortsatt bruke en eldre versjon hvis megleren godtar den.

**Oppføringer som forsvinner.** Har du to oppføringer for samme måler, med samme unike ID, beholder Home Assistant 2027.1 bare én av dem når det starter. De andre slettes, med enheter og entiteter, etter at det er tatt en sikkerhetskopi i `.storage/core.config_entries.unique_id_collisions.<tid>.json`, og det kommer en sak under Reparasjoner ([core#191552](https://github.com/home-assistant/core/pull/191552)). Sjekk før oppdateringen om samme måler står to ganger, og slett den du ikke bruker.

# Logg og diagnostikk

**Feilsøkingslogg:** Innstillinger → Enheter og tjenester → AMS HAN meter → menyen (⋮) → «Aktiver feilsøkingslogging». Gjenta det som feiler, og velg «Deaktiver feilsøkingslogging». Da lastes loggen ned. Den tar også med biblioteket `han`, som logger meldinger det ikke kan lese.

Det samme kan gjøres med handlingen `logger.set_level` under Innstillinger → Verktøy → Handlinger:
```yaml
action: logger.set_level
data:
  custom_components.amshan: debug
  han: debug
```
Hele loggen finnes under Innstillinger → System → Logger → «Vis fullstendige logger». Se også [Troubleshooting](https://www.home-assistant.io/docs/configuration/troubleshooting/).

**Diagnostikk:** menyen (⋮) på oppføringen → «Last ned diagnostikk». Den viser oppsettet og hvordan lesingen går. Måler-ID, unik ID og hemmeligheter i portinnstillingen er skjult.

**Før du deler:** feilsøkingsloggen inneholder måler-ID og forbruket ditt, også inne i rammene som logges i hex. Del diagnostikken først. Legg ved loggen i et [issue](https://github.com/toreamun/amshan-homeassistant/issues) bare om du er komfortabel med det.
