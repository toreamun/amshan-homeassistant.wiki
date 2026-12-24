These meters have been tested with data recorded from real meters. Each recording was fed through the whole integration in a Home Assistant test setup: setup, decoding and the sensors. The data came from users who shared it in issues and discussions, from other open source projects, and from our own meters.

**Last tested:** version 2026.12.6 on Home Assistant 2026.12.0. Every meter below was set up and got its sensors.

All recordings were sent over MQTT, in the form the reader produced them: HDLC frames (with and without flags), frames as hex text, packed Tibber Pulse messages, and P1 telegrams. The serial port and TCP connections read the same data, so the decoding is the same, but they were not part of this test.

"Hex dump" and "P1 telegram" mean a recording of the meter messages, as hex text or as the telegram text, shared by another open source project or in an issue. It shows that the meter can be read, not which reader was used.

The country is where the data was recorded, as far as we know. A meter in the list is not a promise that every variant of it works. If yours does not, please [open an issue](https://github.com/toreamun/amshan-homeassistant/issues) with a debug log.

## HAN (DLMS)

| Country | Meter | Reader the data came from |
|---|---|---|
| Norway | Aidon 6515 (single phase) | M-Bus adapter |
| Norway | Aidon 6525 | M-Bus adapter, also over the network; hex dump |
| Norway | Aidon 6534 | Tibber Pulse, hex dump |
| Norway | Aidon 6540 (current transformer) | Tibber Pulse |
| Norway | Kaifa MA105H2E (single phase) | Own circuit, Tibber Pulse |
| Norway | Kaifa MA304H3E | M-Bus adapter, Tibber Pulse |
| Norway | Kaifa MA304H4 | Not known |
| Norway | Kamstrup 6841121 | Serial |
| Norway | Kamstrup 6841131 | hex dump |
| Norway | Kamstrup 6861111 | Not known |
| Sweden | Aidon, Swedish list (6534) | hex dump, Tibber Pulse |
| Sweden | Kaifa MA304H4 (MA304H4PSE) | Not known, hex dump |
| Sweden | Kaifa MA304H4D | hex dump |
| Sweden | Kaifa (type not known) | Tibber Pulse |
| Sweden | Kamstrup 6841131 | hex dump |
| Sweden | Kamstrup 6841138, with three decimals on the display | Tibber Pulse, not known |
| Sweden | Kamstrup (type not known) | Tibber Pulse |
| Denmark | Kamstrup | hex dump |
| Denmark | Kamstrup Omnipower 6841138, with the Norwegian list | hex dump |
| Finland | Kamstrup Omnipower | hex dump |
| Switzerland | Kamstrup Omnipower | hex dump |
| Switzerland | Kamstrup, current transformer list with 34 fields (the same list is used in Denmark) | hex dump |
| Not known | Kamstrup 685 (current transformer), DLMS without HDLC frames | Not known |

## P1 (DSMR)

| Country | Meter | Reader the data came from |
|---|---|---|
| Sweden | Landis+Gyr E360 | Tibber Pulse, P1 telegram |
| Sweden | Kamstrup Omnia | P1 telegram |
| Sweden | Meter sending `/ELL5` | Tibber Pulse |
| Sweden | Aidon 6560 (current and voltage transformer) | Example from the manufacturer's documentation |
| Sweden | Kamstrup (`/KAM5`) | P1 telegram |
| Norway | Kamstrup (`/KAM5`, current transformer) | P1 telegram |
| Denmark | Landis+Gyr E360 | P1 telegram |
| Denmark | Meter sending `/NES5` | P1 telegram |
| Finland | Aidon 7534 | P1 telegram |
| Netherlands (by the format) | Iskra AM550 (single phase) | Tibber Pulse |

## Missing

We have no recorded data from, among others, Aidon 6550 and 6560 over HAN.

Some meters send lists that the integration cannot read yet. In the test, these were not set up: Iskraemeco, Landis+Gyr and Elgama meters that send DLMS over HAN, some Kamstrup lists, and encrypted data. If you can share data from a meter that is not in the list, please open an issue with a debug log of `custom_components.amshan`. The log contains your meter id and your consumption, also inside the raw frames.
