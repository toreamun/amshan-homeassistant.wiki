The integration supports devices that send the whole data stream from the meter through a serial port (common for USB devices) or the network (address and port). Network is often useful when Home Assistant runs on another machine than the one the M-Bus device is connected to, see [Remote M-Bus device](Remote-M-Bus-device).

# M-Bus device
You need an [M-Bus](https://en.wikipedia.org/wiki/Meter-Bus) slave device connected to the HAN (Home Area Network) port of your meter. When the HAN port has an RJ45 socket, pins 1 and 2 are used. Connect pins 1 and 2 to the two terminals of the M-Bus slave device, which is then connected to a computer. An easy way to make the cable is to cut one end off an ordinary network cable. In most cables pin 1 is orange and white and pin 2 is orange (T568B); in a cable wired as T568A they are green and white and green. If you are not sure, check with a multimeter. Most USB devices then become a serial port on the computer. You can use software such as `ser2net` or `socat` to send the data over the network if Home Assistant runs on another computer.

![An M-Bus slave device on USB.](https://user-images.githubusercontent.com/12134766/146074371-e3e4468a-7f5c-4ed6-8496-073666c1b0de.png)

![An RJ45 cable from the HAN port to an M-Bus adapter on a Raspberry Pi.](https://github.com/user-attachments/assets/3dc74da1-f2ea-4c60-a0bd-0e34649a09b2)

## Buying an M-Bus USB slave

The integration has been tested with several simple M-Bus USB devices sold on [eBay](https://www.ebay.com/sch/i.html?_nkw=mbus+usb+slave) and [AliExpress](https://www.aliexpress.com/premium/mbus-usb-slave.html). Search for "MBUS USB slave". **Problems have been reported with one type that looks like a black box with a cable.** Otherwise most seem to work. Please report your experience.

# The USB adapter in Linux
- **Use the name under `/dev/serial/by-id/`**, not `/dev/ttyUSB0` and the like (see [Configuration](Configuration)). The number can change: in our tests the same adapter was `ttyUSB0` on one machine and `ttyUSB1` in a virtual machine, while the name under `/dev/serial/by-id/` was the same in both.
- **Home Assistant in a virtual machine** (such as Proxmox): pass the USB adapter through to the virtual machine by vendor and product ID. In Proxmox it is for example `qm set <vmid> -usb1 host=067b:2303` for a Prolific PL2303 (find the ID with `lsusb`). Then choose the port under `/dev/serial/by-id/` in the integration.
- **If the adapter disappears for a while** (unplugged, or lost by the virtual machine), the integration connects again by itself when the port is back, with growing intervals up to one minute. Home Assistant does not need a restart.
- **Home Assistant in a container** (Docker): the container must be allowed to use the device.
  - With `--privileged` (`privileged: true` in Docker Compose), as the [Home Assistant installation guide](https://www.home-assistant.io/installation/linux#docker-compose) does: also add `-v /dev:/dev` (in Docker Compose `/dev:/dev` under `volumes:`). The names under `/dev/serial/by-id/` then exist in the container, also for an adapter plugged in later. `--device /dev/serial/by-id/usb-…` does **not** work together with `--privileged`: Docker skips it when the path is the same in the container.
  - Without `--privileged`: pass the device to the container with `--device /dev/serial/by-id/usb-…` (`devices:` in Docker Compose), and use the same name in Home Assistant. Mounting `/dev` as a volume (`-v /dev:/dev`) is not enough: the port is visible, but cannot be opened ("Operation not permitted").
- **Home Assistant OS** gives Home Assistant access to USB serial ports without extra setup. If Home Assistant OS runs in a virtual machine, the adapter must first be passed through to the virtual machine (see above).
- **Home Assistant installed directly on Linux** (Core in a virtual environment): the user running Home Assistant needs access to the port, usually by being in the group that owns it, often `dialout` (`sudo usermod -aG dialout USERNAME`, then restart Home Assistant). `ls -l /dev/serial/by-id/` shows which port the name points to, and `ls -l` on the port shows the group.
- The setup says "Home Assistant does not have access to the serial port" when the port exists but cannot be opened because of access, and "Serial port not found" when it does not exist where Home Assistant runs.
- **Programs other than Home Assistant** (such as ser2net or your own script) running as a normal user: on many Linux distributions (such as Ubuntu) the serial port belongs to the group `dialout`, and the user must be in it to open the port (`sudo usermod -aG dialout USERNAME`, then log out and in again).

# The OSS chip
The [OSS chip](https://oss.no/) (for Norwegian meters) can be connected to a computer with a USB cable. It then becomes a serial port like a generic M-Bus device. Some OSS chips send each line break in the data as two characters, and the meter data then cannot be read yet, see [#48](https://github.com/toreamun/amshan-homeassistant/issues/48).

<img src="https://oss.no/static/1916d632a5f39c6e7fe6cdf5226349b2/3bf79/oss_box_v4%402x.png" width="500" alt="The OSS chip">
