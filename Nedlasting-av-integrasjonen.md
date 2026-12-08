Integrasjonen er en Home Assistant Custom integration. Den enkleste måten er å laste den ned med [HACS](https://hacs.xyz/). Da får du også varsel om oppdateringer fra HACS i Home Assistant.

Integrasjonen krever Home Assistant 2026.11 eller nyere (fra versjon 2026.12.0).

### Nedlasting med HACS

- Velg HACS i hovedmenyen
- Velg Integrations
- Velg på "Explore & download repositories"
- Søk etter AMSHAN og velg dette
- Velg "Download this repository with HACS"
- Velg "Download"
- Restart Home Assistant
- Tøm nettleseren sin cache. Hvis du ikke gjør dette risikerer du å ikke finne integrasjonen i listen av tilgjengelige integrasjoner.

### Nedlasting uten HACS på Home Assistant OS

- Gå til Supervisor panel og installer en SSH add-on
- Start SSH add-on
- Gå til SSH add-on
- Bytt katalog til config
- Lag katalogen custom_components hvis den ikke eksisterer.
- Bytt katalog til custom_components
- Last ned amshan

```
wget https://github.com/toreamun/amshan-homeassistant/releases/latest/download/amshan.zip
```

- Pakk ut filene til katalogen amshan

```
unzip amshan.zip -d amshan       
```

- Slett amshan.zip

```
rm amshan.zip
```

- Restart Home Assistant
- Tøm nettleseren sin cache. Hvis du ikke gjør dette risikerer du å ikke finne integrasjonen i listen av tilgjengelige integrasjoner.

### Nedlasting uten HACS i container

- Åpne en terminal
- Bytt katalog Home Assistant sin config katalog
- Lag katalogen custom_components hvis den ikke eksisterer.
- Bytt katalog til custom_components
- Last ned amshan

```
wget https://github.com/toreamun/amshan-homeassistant/releases/latest/download/amshan.zip
```

- Pakk ut filene til katalogen amshan

```
unzip amshan.zip -d amshan       
```

- Slett amshan.zip

```
rm amshan.zip
```

- Restart Home Assistant
- Tøm nettleseren sin cache. Hvis du ikke gjør dette risikerer du å ikke finne integrasjonen i listen av tilgjengelige integrasjoner.