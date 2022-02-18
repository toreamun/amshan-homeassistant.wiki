
# Logg
Man kan endre loglevel til debug for integrasjonen (custom_components.amshan: debug). Se mer om hvordan her: https://www.home-assistant.io/integrations/logger/
Loggen finner man i filsystemet eller ved å gå til http://homeassistant.local:8123/config/logs og klikke på knappen "Load full Home Assistant log" helt nederst.

Logg level kan settes med en service i Developer Tools (http://homeassistant.local:8123/developer-tools/service). Velg "Go to yaml mode" og lim inn:
```yaml
service: logger.set_level
data:
  custom_components.amshan: debug
```


# MQTT

Når MQTT benyttes er det [MQTT komponenten i Home Assistant](https://www.home-assistant.io/integrations/mqtt/) som benyttes. I konfigurasjonen av Home Assistant MQTT (http://homeassistant.local:8123/config/mqtt eller Configuration -> Integrations -> MQTT -> Configure) så er det mulig å se hva som blir sendt til et MQTT topic. Se  også https://www.home-assistant.io/docs/mqtt/testing/

![image](https://user-images.githubusercontent.com/12134766/154487381-5846a218-c233-478e-9fcf-59838d02288b.png)

For topic er # et wildcard. Hvis du bare skriver inn # vil du få alt som sendes til MQTT. Skriver du inn f.feks tibber/# vil du se alt som sendes til topic tibber og eventuelle under-topic.

Hvis du ikke ser noen data er det problemet oppkoblingen fra din leser til HA MQTT.
