Integrasjonen støtter enheter som sender hele datastrømmen fra måleren via serieport (vanlig for USB-enheter) eller nettverk (adresse og port). Nettverk er ofte aktuelt når Home Assistant kjører på en annen maskin enn den M-BUS-enheten er koblet til, se [Fjerntilkoblet M-BUS-enhet](Fjerntilkoblet-MBUS-enhet).

# M-BUS enhet
Du trenger å ha en [M-BUS](https://en.wikipedia.org/wiki/Meter-Bus) slave enhet tilkoblet HAN (Home Area Network) porten på din måler. Når HAN-porten har en RJ45 kontakt benyttes pinn 1 og 2. Du må koble pinn 1 og 2 til de to koblingspunktene på M-BUS-slaveenheten, som så kobles til en datamaskin. De fleste USB-enheter blir da en serieport på datamaskinen. Du kan benytte programvare (f.eks. `ser2net` eller `socat`) for å sende data over TCP/IP hvis Home Assistant kjører på en annen datamaskin.

![image](https://user-images.githubusercontent.com/12134766/146074371-e3e4468a-7f5c-4ed6-8496-073666c1b0de.png)

![example-with-rj45-and-raspeberry-pi](https://github.com/user-attachments/assets/3dc74da1-f2ea-4c60-a0bd-0e34649a09b2)

## Kjøpe M-BUS USB slave

Denne integrasjonen har blitt testet med flere ulike enkle M-BUS USB-enheter solgt på [eBay](https://www.ebay.com/sch/i.html?_nkw=mbus+usb+slave) og [AliExpress](https://www.aliexpress.com/premium/mbus-usb-slave.html). Søk etter MBUS USB slave. **Det er rapportert om problemer med en type som ser ut som en svart boks med ledning.** Ellers ser det meste ut til å fungere. Rapporter gjerne dine erfaringer.

# USB-adapteren i Linux
- **Bruk navnet under `/dev/serial/by-id/`**, ikke `/dev/ttyUSB0` og lignende (se [Konfigurering i Home Assistant](Konfigurering-i-Home-Assistant)). Nummeret kan endre seg: samme adapter har i våre tester vært `ttyUSB0` på én maskin og `ttyUSB1` i en virtuell maskin, mens navnet under `/dev/serial/by-id/` var det samme begge steder.
- **Home Assistant i en virtuell maskin** (f.eks. Proxmox): send USB-adapteren videre til den virtuelle maskinen etter produsent- og produkt-ID. I Proxmox er det for eksempel `qm set <vmid> -usb1 host=067b:2303` for en Prolific PL2303 (ID-en finner du med `lsusb`). Velg så porten under `/dev/serial/by-id/` i integrasjonen.
- **Hvis adapteren forsvinner en stund** (trekkes ut, eller den virtuelle maskinen mister den), kobler integrasjonen til igjen av seg selv når porten er tilbake, med økende mellomrom opptil ett minutt. Home Assistant trenger ikke startes på nytt.
- **Home Assistant i en container** (Docker): containeren må få bruke enheten.
  - Med `--privileged` (`privileged: true` i Docker Compose), slik [installasjonsveiledningen til Home Assistant](https://www.home-assistant.io/installation/linux#docker-compose) gjør: legg også til `-v /dev:/dev` (i Docker Compose `/dev:/dev` under `volumes:`). Da finnes navnene under `/dev/serial/by-id/` i containeren, også for en adapter som kobles til senere. `--device /dev/serial/by-id/usb-…` virker **ikke** sammen med `--privileged`: Docker hopper over den når stien er den samme i containeren.
  - Uten `--privileged`: gi enheten til containeren med `--device /dev/serial/by-id/usb-…` (`devices:` i Docker Compose), og bruk det samme navnet i Home Assistant. Det holder ikke å montere `/dev` som volum (`-v /dev:/dev`): porten er synlig, men kan ikke åpnes («Operation not permitted»).
- **Home Assistant OS** gir Home Assistant tilgang til USB-serieporter uten ekstra oppsett. Kjører Home Assistant OS i en virtuell maskin, må adapteren først gis til den virtuelle maskinen (se over).
- **Home Assistant installert rett på Linux** (Core i et virtuelt miljø): brukeren som kjører Home Assistant, må ha tilgang til porten, vanligvis ved å være med i gruppa som eier den, ofte `dialout` (`sudo usermod -aG dialout BRUKERNAVN`, start så Home Assistant på nytt). `ls -l /dev/serial/by-id/` viser hvilken port navnet peker på, og `ls -l` på porten viser gruppa.
- Oppsettet sier «Home Assistant har ikke tilgang til serieporten» når porten finnes, men ikke kan åpnes på grunn av tilgang, og «Fant ikke serieporten» når den ikke finnes der Home Assistant kjører.
- **Andre programmer enn Home Assistant** (f.eks. ser2net eller et eget skript) som kjører som vanlig bruker: på mange Linux-distribusjoner (f.eks. Ubuntu) tilhører serieporten gruppa `dialout`, og brukeren må være med i den for å få åpnet porten (`sudo usermod -aG dialout BRUKERNAVN`, logg så ut og inn igjen).

# Oss brikken
[Oss brikken](https://oss.no/) (for norske målere) kan kobles til en datamaskin med en USB-kabel. Da blir den til en serieport tilsvarende en generisk MBUS-enhet. Noen OSS-brikker sender hvert linjeskift i dataene som to tegn, og da kan målerdataene ikke leses ennå, se [#48](https://github.com/toreamun/amshan-homeassistant/issues/48).

<img src="https://oss.no/static/1916d632a5f39c6e7fe6cdf5226349b2/3bf79/oss_box_v4%402x.png" width="500" alt="bilde-oss-brikke">

