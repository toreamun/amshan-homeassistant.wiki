When the integration is installed from the Marketplace, the setup opens by itself. Otherwise: Settings → Devices & services → Add integration, and search for "AMS HAN meter". See also [Installation](Installation).

Choose how the meter is connected: "USB adapter or serial port", "Network (TCP)" or "MQTT".

The setup then waits for a message from the meter to find the manufacturer, type and meter ID. Some meters, such as Kaifa, first send a short list without the meter ID; the setup then waits up to 12 seconds more. If no data that can be read comes, see [Troubleshooting](Troubleshooting).

A meter that does not send its meter ID gets no unique ID. It can only be added on a connection that no other entry uses.

# Serial port

Choose the port in the list. It also shows ESPHome serial proxies. On Linux, use the name under `/dev/serial/by-id/`, as it stays the same when the adapter is plugged in again. See [The USB adapter in Linux](Readers-serial-port-and-network#the-usb-adapter-in-linux).

Baud rate and parity are "Auto" under "Advanced". The setup then tries 2400 with even (E), no (N) and odd (O) parity, 115200 with no parity and 9600 with even and no parity, until the meter can be read, and stores what worked. You can choose one of them and leave the other on "Auto".

A port on another machine can be entered as `rfc2217://HOST:PORT` (RFC 2217: baud rate and parity are set in Home Assistant), or as `socket://HOST:PORT` or `tcp://HOST:PORT` (raw TCP: baud rate and parity are set in the device). See [Remote M-Bus device](Remote-M-Bus-device).

# Network (TCP)

Enter the host name or IP address and the port of the device that shares the HAN port, such as ser2net or ESPHome. Baud rate and parity are set in the device. See [Remote M-Bus device](Remote-M-Bus-device).

# MQTT

The MQTT integration in Home Assistant must be set up first. Enter the topic the reader publishes to; for Tibber Pulse it is the topic set up in Pulse. If the reader sends the lists to different topics, enter one topic in each field. See [Readers MQTT](Readers-MQTT).

# Change the connection

Select "Reconfigure" in the menu (⋮) of the entry to change the port, address or topic without losing the history. The setup reads the meter again and checks that it is the same meter.

# Options

Select "Configure" on the entry.

**Current transformer ratio (scale factor):** only for meters connected through a current transformer, such as Aidon 6540 and 6550. Some of these meters send the values without applying the ratio. Enter the ratio on the transformer: the plate below shows 200/5 A, so enter 40. Your grid company can also tell you. It applies to current, power and energy. If it is changed after energy statistics exist, the statistics get a jump, which you correct under Settings → Tools → Statistics.

![The rating plate of a current transformer, with 200/5 A.](https://user-images.githubusercontent.com/25711055/195438560-5285f71c-37a6-4f5c-9185-fb4d07492c81.jpg)

**Decimals of the energy on the display (Kamstrup):** Kamstrup meters with the Norwegian list send the energy counters without a resolution. The integration reads them in 10 Wh, which gives two decimals in kWh on the display. Some meters, many in Sweden, are set up with three decimals and send in Wh. Nothing in the data tells the two apart, so choose what the display shows. The setup asks when it finds such a meter. If it is changed after energy statistics exist, the statistics get a jump, which you correct under Settings → Tools → Statistics. Other meters, and P1 from Kamstrup, are not affected.

# Energy dashboard

Which sensors to use in the energy dashboard, and how to connect them, is in the [README](https://github.com/toreamun/amshan-homeassistant#energy-dashboard). In short: use the live energy sensors for Norwegian meters, and do not use both the hourly sensor and the live sensor for the same direction, or your use is counted twice.
