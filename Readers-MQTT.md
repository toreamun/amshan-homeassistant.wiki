The integration can receive meter messages from MQTT as binary DLMS messages or as ASCII P1 telegrams. DLMS messages can be the whole HDLC frame (with or without the flag sequence) as the meter sends it, or only the meter data from inside the HDLC frame. The reader must send the data from the meter as it is: a reader that only sends ready-made values as JSON cannot be used.

From Tibber Pulse, messages where several meter messages are packed together are also read, see below.

# Tibber Pulse
[Tibber Pulse](https://tibber.com/no/store/produkt/pulse) normally publishes the messages from the meter to an MQTT server in the cloud. You can set Tibber Pulse up to publish to a topic on a local MQTT server (such as the Mosquitto broker app in Home Assistant), and set this integration up to listen to those messages. Note that you then no longer get the readings in the Tibber app, as they are no longer sent to Tibber's MQTT server. In Sweden, Tibber Pulse comes in two variants (P1/RJ12 and HAN/RJ45), depending on the meter.

If you decide to buy a Tibber Pulse to use with this integration, you are welcome to use this [invitation](https://tibber.com/no/invite/230c1af6) with the referral code `230c1af6`. There is of course no guarantee that Tibber will not change the firmware in a way that affects local MQTT.

To send to your own MQTT server, Pulse must be put in access point mode:

- Connect Pulse to USB power (computer, power bank or charger).
- Hold the small reset button on the side with something thin (such as a paper clip) until the light blinks fast.
- Find the Wi-Fi access point of Pulse and connect with the password printed in bold on the back of Pulse. Then go to [http://10.133.70.1/](http://10.133.70.1/).
- Enter the details of your local Wi-Fi and your MQTT server:
  - `ssid`: the name of your local Wi-Fi
  - `psk`: the password of your local Wi-Fi
  - `mqtt_url`: the address of your MQTT server as `username:password@host` (such as myusername:secret@192.168.1.200), or just `host` (such as 192.168.1.200) if your MQTT server does not use authentication.
  - `mqtt_port`: the TCP port of your MQTT server, normally 1883.
  - `mqtt_topic`: the topic Pulse publishes to, such as pulse/publish. Note what you enter. **This is the topic to use when you set up the integration.**
  - `mqtt_topic_sub`: the topic Pulse listens to. It is **not** used by the integration, but enter something (such as pulse/subscribe). This topic must **not** be the same as `mqtt_topic`, and should be a topic where no messages are sent. Avoid wildcard (#) topics.
  - `ca_cert/certificate/private_key`: leave these empty unless you have an advanced MQTT setup with SSL and certificate authentication. In that case you probably know what to enter.
  - `update_url`: if the field is shown, it must have an address. Enter a dummy address, such as http://1.1.1.1 (**http:// is required**). The field is not in newer firmware.
  - Select "Send" to store the changes in Pulse. Reload the page to check that the change is stored. Then select "Apply" for Pulse to connect to your Wi-Fi and MQTT server. After a few seconds Pulse should light blue, and you can go on to [set up the integration](Configuration). Steady green means that Pulse is in access point mode, and steady blue that it is connected to your Wi-Fi and can reach the MQTT server. See [Tibber's description of the Pulse colours](https://support.tibber.com/nb/articles/4605625-har-du-problemer-med-a-koble-pulse-til-tibber-appen) (Norwegian).


## Packed messages from Pulse

Pulse can collect the meter messages for about ten seconds and send them together in one packed MQTT message, instead of one meter message per MQTT message. We have seen this with both the HAN and the P1 variant. After starting, Pulse usually sends one meter message at a time for a few minutes before it starts packing.

The integration unpacks them, both from the HAN variant (RJ45, Norwegian and Swedish DLMS meters) and from the P1 variant (RJ12, Swedish P1 meters), where the telegrams are also compressed.

Pulse also sends status messages and text (such as `Debug: …`) on the same topic. These give no meter values.

The format is not documented by Tibber, and new firmware can change it. If the log shows a warning that starts with `Tibber Pulse envelope of … octets not fully understood`, what can be read is used, but please [report it](https://github.com/toreamun/amshan-homeassistant/issues) with the Pulse firmware. See [Log and diagnostics](Troubleshooting#log-and-diagnostics) about what you should share.

# AmsToMqttBridge and amsleser.no
[AmsToMqttBridge](https://github.com/gskjold/AmsToMqttBridge), which is used by [amsleser.no](https://amsleser.no), is supported from release [v2.1.0](https://github.com/gskjold/AmsToMqttBridge/releases/tag/v2.1.0). The reader from amsleser.no needs neither a battery nor a power supply. The reader must be set up to publish raw data ("Raw data (bytes)") to MQTT. If it sends JSON, the integration cannot read it.

# energyintelligence.se P1 meter readers
energyintelligence.se sells several kinds of Swedish [P1 readers](https://energyintelligence.se/shop/product-category/p1-han-readers), both kits and complete readers.

![The P1 reader from energyintelligence.se.](https://energyintelligence.se/shop/wp-content/uploads/2022/01/EnergyReader1_1-324x324.jpg)
![The P1 reader with Ethernet from energyintelligence.se.](https://energyintelligence.se/shop/wp-content/uploads/2022/01/EnergyReaderEth1-1-324x324.jpg)

These readers send both the whole message and single values to different MQTT topics. The topic to use is `esp32_SERIALNO/raw`, where SERIALNO is the serial number of the device.
