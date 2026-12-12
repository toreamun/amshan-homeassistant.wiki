These meters have been tested with data recorded from real meters. Each recording was fed through the whole integration in a Home Assistant test setup: setup, decoding and the sensors. The data came from users who shared it in issues and discussions, from other open source projects, and from our own meters.

**Last tested:** version 2026.12.3 on Home Assistant 2026.12.0. Every meter below was set up and got its sensors, without warnings.

All recordings were sent over MQTT, in the form the reader produced them: HDLC frames (with and without flags), frames as hex text, packed Tibber Pulse messages, and P1 telegrams. The serial port and TCP connections read the same data, so the decoding is the same, but they were not part of this test.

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
| Norway | Kamstrup 6861111 | Not known |
| Sweden | Aidon, Swedish list (6534) | hex dump, Tibber Pulse |
| Sweden | Kaifa MA304H4 (MA304H4PSE) | Not known |
| Sweden | Kamstrup 6841131 | hex dump |
| Sweden | Kamstrup (type not known) | Tibber Pulse |
| Switzerland | Kamstrup, current transformer list with 34 fields (the same list is used in Denmark) | hex dump |
| Not known | Kamstrup 685 (current transformer), DLMS without HDLC frames | Not known |

## P1 (DSMR)

| Country | Meter | Reader the data came from |
|---|---|---|
| Sweden | Landis+Gyr E360 | Tibber Pulse, P1 telegram |
| Sweden | Kamstrup Omnia | P1 telegram |
| Sweden | Meter sending `/ELL5` | Tibber Pulse |
| Sweden | Aidon 6560 (current and voltage transformer) | Example from the manufacturer's documentation |
| Netherlands (by the format) | Iskra AM550 (single phase) | Tibber Pulse |

## Missing

We have no recorded data from, among others, Aidon 6550 and 6560 over HAN, or from meters in Denmark. If you can share data from a meter that is not in the list, please open an issue with a debug log of `custom_components.amshan`. The log shows your meter id and your consumption; you can replace the meter id before you share it.
