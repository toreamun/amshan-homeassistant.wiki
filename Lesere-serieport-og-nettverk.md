Integrasjonen støtter enheter som "streamer" all data fra målerem via serieport (vanlig for USB-enenter) eller nettverk (TCP-IP addresse/port). Sistnevnte er ofte aktuelt om Home Assistant kjører på en annen maskin en den M-BUS er tilkoblet.

# M-BUS enhet
Du trenger å ha en [M-BUS](https://en.wikipedia.org/wiki/Meter-Bus) slave enhet tilkoblet HAN (Home Area Network) porten på din måler. Når HAN-porten har en RJ45 kontakt benyttes pinn 1 og 2. Du må koble pinn 1 og 2 til de to koblingspunktene på M-BUS-slaveenheten, som så kobles til en datamaskin. De fleste USB-enheter blir da en serieport på datamaskinen. Du kan benytte programvare (f.eks. `ser2net` eller `socat`) for å sende data over TCP/IP hvis Home Assistant kjører på en annen datamaskin.

![image](https://user-images.githubusercontent.com/12134766/146074371-e3e4468a-7f5c-4ed6-8496-073666c1b0de.png)

![146074371-e3e4468a-7f5c-4ed6-8496-073666c1b0de](https://github.com/user-attachments/assets/86d4d5ad-7539-4089-a986-762335809caf)

## Kjøpe M-BUS USB slave

Denne integrasjonen har blitt testet med flere ulike enkle M-BUS USB-enheter solgt på [eBay](https://www.ebay.com/sch/i.html?_nkw=mbus+usb+slave) og [AliExpress](https://www.aliexpress.com/premium/mbus-usb-slave.html). Søk etter MBUS USB slave. **Det er rapportert om problemer med en type som ser ut som en svart boks med ledning.** Ellers ser det meste ut til å fungere. Rapporter gjerne dine erfaringer.

# Oss brikken
[Oss brikken](https://oss.no/) (for norske målere) kan kobles til en datamaskin med en USB-kabel. Da blir den til en serieport tilsvarende en generisk MBUS-enhet. 

<img src="https://oss.no/static/1916d632a5f39c6e7fe6cdf5226349b2/3bf79/oss_box_v4%402x.png" width="500" alt="bilde-oss-brikke">

