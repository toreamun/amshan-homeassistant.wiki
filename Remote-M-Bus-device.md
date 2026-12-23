You can connect to an M-Bus device on the network by choosing "Network (TCP)" in the setup. If the device is connected to something that runs Linux, [ser2net](https://github.com/cminyard/ser2net) is a good choice. If you have made a reader with ESPHome, see [ESPHome](#esphome) below. [ESP-LINK](https://github.com/jeelabs/esp-link) may also be an option.

# ser2net
The simplest is **raw TCP** in ser2net (`accepter: tcp,PORT`). Only the data is sent, so the baud rate and parity are set in ser2net, not in Home Assistant. Choose "Network (TCP)" in the setup, and enter the address of the machine with ser2net and the port.

**RFC 2217** (`accepter: telnet(rfc2217),tcp,PORT`) also works. Then choose "USB adapter or serial port" in the setup and enter `rfc2217://HOST:PORT` in the serial port field. Baud rate, data bits, parity and stop bits are set in Home Assistant and sent to ser2net.

The URL type must match the setup of ser2net. `rfc2217://` to raw TCP (`accepter: tcp,PORT`) can give "Could not connect" after a few seconds, and `socket://` or `tcp://` to RFC 2217 can give "Data came, but could not be read" or "No readable data came from the meter". If you get one of them, check the `accepter` line in ser2net.

This configuration for ser2net 4 (`/etc/ser2net.yaml`) makes an M-Bus device with 2400 baud, even parity, 8 data bits and one stop bit available on TCP port 3001:

```
connection: &han
   accepter: tcp,3001
   enable: on
   options:
      kickolduser: true
   connector: serialdev,/dev/serial/by-id/usb-YOUR-ADAPTER-NAME,2400e81,local
```

Replace `usb-YOUR-ADAPTER-NAME` with the name the adapter has under `/dev/serial/by-id/` (`ls /dev/serial/by-id/`). See [Readers serial port and network](Readers-serial-port-and-network#the-usb-adapter-in-linux) for why.

Older versions of ser2net use `/etc/ser2net.conf`. The equivalent line is:
`3001:raw:600:/dev/serial/by-id/usb-YOUR-ADAPTER-NAME:2400 8DATABITS EVEN 1STOPBIT`

## When the connection breaks
- **ser2net is restarted:** the integration notices that the connection is closed, and connects again by itself after a few seconds.
- **The machine with ser2net restarts or loses power or network:** the connection is then not always closed. The integration notices that no data comes. The sensors become unavailable when no data has come for a while, based on how often the meter sends (between 30 seconds and 10 minutes), and the connection is closed and opened again. If the machine is still gone, the integration tries again a little later, and connects as soon as it is back ([#42](https://github.com/toreamun/amshan-homeassistant/issues/42)).
- **`kickolduser: true`** lets a new connection take over when the port is already in use. By default ser2net accepts only one connection per port. If Home Assistant restarts while ser2net has not yet noticed that the old connection is gone, the new connection is otherwise refused until ser2net lets go of the old one.

## Several readers of the same meter
Only one program should read directly from the serial port. If several programs need the data from the meter, ser2net can share it: with `max-connections` each connection gets the whole data stream.

```
   options:
      kickolduser: true
      max-connections: 2
```

Note that one connection that stops taking data holds back all the others. We have not tried this ourselves; please report your experience.

# ESPHome
With an ESP32 and an M-Bus to TTL adapter, [ESPHome](https://esphome.io/) can make the HAN port available on the network.

**Serial proxy:** the [serial proxy](https://esphome.io/components/serial_proxy/) (`serial_proxy`) is shown by Home Assistant as a serial port. Choose it in the list under "USB adapter or serial port".

**UART TCP:** from ESPHome 2026.10 the component [UART TCP](https://esphome.io/components/uart_tcp/) (`uart_tcp`) is built in. It gives a raw TCP port, like ser2net does. Baud rate, parity and stop bits are set on `uart:`. Choose "Network (TCP)" in the setup, and enter the address of the ESP and the port.

This configuration makes an M-Bus device with 2400 baud, even parity, 8 data bits and one stop bit available on TCP port 3001:

```yaml
uart:
  id: han_uart
  rx_pin: GPIO16  # the pin the adapter is connected to
  baud_rate: 2400
  data_bits: 8
  parity: EVEN
  stop_bits: 1

uart_tcp:
  - uart_id: han_uart
    role: server
    port: 3001
```

- UART TCP takes one connection at a time. A new connection is let in only when the old one is closed.
- The integration notices when no data comes, for example when the ESP restarts, and connects again by itself (see [When the connection breaks](#when-the-connection-breaks)).
- With older ESPHome you can use the external component [Stream server for ESPHome](https://github.com/oxan/esphome-stream-server). It also gives a raw TCP port (6638 by default).

We have not tried this with an ESP ourselves; please report your experience.
