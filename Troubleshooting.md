Start with the message you see. If the advice does not help, see [Log and diagnostics](#log-and-diagnostics) at the bottom.

# Messages in the setup

| Message | Means | Do this |
| --- | --- | --- |
| No readable data came from the meter … | No meter data that could be read came in time | Check that the reader sits in the HAN port, and that the port is opened (in Norway, ask your grid company). Network: check the device at the other end, and with ser2net that the URL type matches `accepter`. MQTT: check the topic, and that the reader sends raw data, not JSON ([see below](#mqtt)) |
| Data came, but could not be read … | Usually the wrong baud rate or parity | Serial port: choose the baud rate and parity under "Advanced" if "Auto" did not find them. Network: check the settings in the device, such as ser2net, and that it sends raw data. With the OSS chip, see [#48](https://github.com/toreamun/amshan-homeassistant/issues/48) |
| Serial port not found … | The device does not exist where Home Assistant runs | Check that the adapter is plugged in, and choose it in the list. If Home Assistant runs in a container or a virtual machine, the device must be passed through to it, see [The USB adapter in Linux](Readers-serial-port-and-network#the-usb-adapter-in-linux) |
| Home Assistant does not have access to the serial port … | The port exists, but cannot be opened | See [The USB adapter in Linux](Readers-serial-port-and-network#the-usb-adapter-in-linux) |
| The serial port is in use by another program, or by another entry … | Something else has the port | If you are adding a meter that is already set up, nothing more is needed. Otherwise, stop the other program, or delete or disable the other entry. Only one can read from the port |
| The serial port is neither a device name nor a URL of a supported type … | Misspelled, written as `host:port` without a type, or a type that is not supported, such as `hwgrep://` | Choose the port in the list, or put `rfc2217://`, `socket://` or `tcp://` before `HOST:PORT` |
| Could not connect … | The connection could not be made | Check the address and port, that the device is on, that no other program is connected to it, and that no firewall stops the connection. With ser2net, see [Remote M-Bus device](Remote-M-Bus-device#ser2net) about `accepter` and the URL type |
| No connection within 10 seconds … | The address did not answer in time | Check that the device is on and can be reached from Home Assistant |
| Host not found … | Home Assistant did not find the host name | Check the name, or use the IP address |
| The meter was read, but the serial port was not released in time … | The port was not free again after the setup read the meter | Try again in a moment |
| Check that the MQTT integration is set up and enabled … | The MQTT integration is missing or disabled | Set up the [MQTT integration](https://www.home-assistant.io/integrations/mqtt/) first |
| Could not open the serial port. See the log … | Another error, such as a setting the port does not support | See the [log](#log-and-diagnostics) |

# Sensors become unavailable

The sensors become unavailable when no data that can be read has come for a while, based on how often the meter sends (between 30 seconds and 10 minutes), and available again with the next message. A network connection is closed and opened again by itself. If they do not come back, check the reader and the connection to it. For network, see [When the connection breaks](Remote-M-Bus-device#when-the-connection-breaks).

# MQTT

See what the reader sends: go to the MQTT integration under Settings → Devices & services, select "Configure", enter the topic under "Listen to a topic", and select "Start listening". `#` is a wildcard: `tibber/#` shows everything under `tibber`. Use it only to look; the setup needs the exact topic. See also [Testing your setup](https://www.home-assistant.io/docs/mqtt/testing/).

If you see nothing, check that you listen to the topic the reader publishes to, and that the reader is connected to the same broker as Home Assistant. If you see processed data, such as values in JSON, the reader does not send raw data; see [Readers MQTT](Readers-MQTT) for how to set it.

## Tibber Pulse: "not fully understood" in the log
This does not stop the readings. The message `Tibber Pulse envelope of … octets not fully understood: …` means that a packed message from Pulse held a part the integration does not know yet, for example after new firmware. Everything else in the message is read as normal, and the message is logged only once per start of Home Assistant. We would like to hear about it in an [issue](https://github.com/toreamun/amshan-homeassistant/issues), with the whole message and the Pulse firmware, so the integration can learn the new part.

# Home Assistant 2027.1

**MQTT version 5 only.** In the development version that becomes Home Assistant 2027.1, the MQTT integration connects to the broker with MQTT version 5 only ([core#195316](https://github.com/home-assistant/core/pull/195316)). If the broker cannot do version 5, a repair shows up under Settings → Repairs, and entries that use MQTT show "MQTT is not available". It is the broker that must be updated. The reader, such as Tibber Pulse, can still use an older version if the broker accepts it.

**Entries that disappear.** If you have two entries for the same meter, with the same unique ID, Home Assistant 2027.1 keeps only one of them when it starts. The others are deleted, with devices and entities, after a backup is made in `.storage/core.config_entries.unique_id_collisions.<time>.json`, and a repair shows up ([core#191552](https://github.com/home-assistant/core/pull/191552)). Before updating, check whether the same meter is listed twice, and delete the one you do not use.

# Log and diagnostics

**Debug log:** Settings → Devices & services → AMS HAN meter → menu (⋮) → "Enable debug logging". Repeat what fails, and select "Disable debug logging". The log is then downloaded. It also includes the `han` library, which logs meter messages it cannot decode.

The same can be done with the action `logger.set_level` under Settings → Tools → Actions:
```yaml
action: logger.set_level
data:
  custom_components.amshan: debug
  han: debug
```
The whole log is under Settings → System → Logs → "Show full logs". See also [Troubleshooting](https://www.home-assistant.io/docs/configuration/troubleshooting/) in the Home Assistant documentation.

**Diagnostics:** menu (⋮) of the entry → "Download diagnostics". They show the setup and how the reading goes. The meter ID, the unique ID and secrets in the port setting are hidden.

**Before you share:** the debug log contains your meter ID and your energy use, also inside the frames logged in hex. Share the diagnostics first. Attach the log to an [issue](https://github.com/toreamun/amshan-homeassistant/issues) only if you are comfortable with it.
