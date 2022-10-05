Når integrasjonen er lastet ned, Home Assistant er restartet og nettleser cache er tømt installeres integrasjonen på samme måte som andre Home Assistant integrasjoner. Søk etter amshan og legg den til (tøm nettleser cache hvis du ikke finner amshan):

![image](https://user-images.githubusercontent.com/12134766/150140185-a595e7e4-3734-4215-aea6-308c94646387.png)

Velg type tilkobling:

![image](https://user-images.githubusercontent.com/12134766/150011471-424d58fb-efca-437d-9e3f-878fbfe0edc9.png)

# MQTT

For å kunne velge MQTT må du først ha satt opp MQTT-integrasjonen i Home Assistant. Ved oppsett av AMSHAN integrasjonen legger du inn MQTT topic som HAN-port adapter publiserer til. Ved bruk av Tibbe Pulse er dette samme topic som er lagt inn for mqtt_topic i oppsett av Tibber Pulse. Hvis du har en adapter som publiserer de ulike listene som måleren sender til ulike topic kan du legge inn flere separert med komma.

# Serieport

NB! Noen enheter benytter EVEN paritet (standard er ODD) ved tilkobling. Hvis du får problemer med tilknytning i Home Assistant er pariteten den første innstillingen du bør teste å endre hvis du er sikker på at enhetsnavnet er riktig.

Når man benytter en USB enhet på Linux er det ofte lurt å benytte device-by-id enhetsnavn slik at enhetsnavnet ikke endrer seg. Da benytter man et enhetsnavn som starter med `/dev/serial/by-id/`. Du kan finne riktig navn i menyen for host (velg Supervisor -> System -> Host -> ... -> Maskinvare).
![image](https://user-images.githubusercontent.com/12134766/145182598-d3fa3e7b-2784-4f6a-9aed-b90c66de20fa.png)

# Innstillinger

Det er mulig å benytte en skaleringsfaktor for strøm-, effekt- og energimålingene. Noen få målere er ikke tilkoblet direkte til strømnettet, men via en strømomformer med en reduksjonsfaktor som halverer målingene. I det tilfellet kan man benytte skaleringsfaktoren til å få riktige verdier.

# Home Assistant Energy

Når integrasjonen er lagt til kan man koble timesmålingene til Home Assistant Energy. Dette gjør man i Configuration -> Energy. Sensoren for eksport er selvsagt bare aktuell hvis du produserer strøm. Merk at måleren bare sender de aktuelle målingene hver time, og rett etter at integrasjonen er satt opp og frem til neste hele time vil sensorene ha verdi "unknown".

![image](https://user-images.githubusercontent.com/12134766/150300644-ac0c9916-ab25-47c5-a30a-bcf8b8c19aff.png)