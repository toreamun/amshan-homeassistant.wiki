The integration is a custom integration, installed from the Marketplace in Home Assistant. The Marketplace is built into Home Assistant from version 2026.11 and has taken over from HACS. Updates also come there, under Settings → Updates.

The integration requires Home Assistant 2026.11 or newer.

[![Open Home Assistant and show the integration, ready to install.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=toreamun&repository=amshan-homeassistant&category=integration)

### Installing from the Marketplace

- Go to Settings → Marketplace. It is for administrators only.
- The first time, the Marketplace shows a warning that what you install is made by the community. Accept it.
- Search for "amshan", and open the integration. It is called "AMS HAN meter".
- Select "Install". Confirm the version with "Install" again.
- The setup opens when the integration is installed. If you close it, add the integration later under Settings → Devices & services. See [Configuration](Configuration).

Home Assistant does not need a restart the first time the integration is installed. For updates, Home Assistant asks for a restart under Settings → System → Repairs, and can restart for you there.

If you had the integration from HACS, it was moved to the Marketplace by itself when Home Assistant was updated to 2026.11, and it still gets updates.

### Installing without the Marketplace

Use this only if you do not want to use the Marketplace. You then get no notice of new versions, and each new version must be downloaded the same way.

- Open a terminal with access to the configuration folder of Home Assistant, the folder with `configuration.yaml`. On Home Assistant OS you can use the app "Terminal & SSH".
- Create the folder `custom_components` if it does not exist, and go into it.
- Download the integration, unpack it into the folder `amshan`, and delete the zip file:

```
wget -O amshan.zip https://github.com/toreamun/amshan-homeassistant/releases/latest/download/amshan.zip && unzip -o amshan.zip -d amshan && rm amshan.zip
```

- Restart Home Assistant, and add the integration under Settings → Devices & services.

To remove such an installation, delete the folder `custom_components/amshan` and restart Home Assistant.
