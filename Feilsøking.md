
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


# MQTT

Når MQTT benyttes er det [MQTT komponenten i Home Assistant](https://www.home-assistant.io/integrations/mqtt/) som benyttes. I konfigurasjonen av Home Assistant MQTT (http://homeassistant.local:8123/config/mqtt eller Configuration -> Integrations -> MQTT -> Configure) så er det mulig å se hva som blir sendt til et MQTT topic. Se  også https://www.home-assistant.io/docs/mqtt/testing/

![image](https://user-images.githubusercontent.com/12134766/154487381-5846a218-c233-478e-9fcf-59838d02288b.png)

For topic er # et wildcard. Hvis du bare skriver inn # vil du få alt som sendes til MQTT. Skriver du inn f.feks tibber/# vil du se alt som sendes til topic tibber og eventuelle under-topic.

Hvis du ikke ser noen data er det problemet oppkoblingen fra din leser til HA MQTT.
