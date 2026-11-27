# splunk-detection-pipeline
Testing av Splunk og Splunk SOAR for deteksjon og respons

Jeg har satt opp en lab i VMware Workstation. Målet er å angripe egen lab med Atomic Red Team, oppdage det med detections lagret som kode, og automatisere respons med SOAR.
Detecions skal gå gjennom splunk som er i kubernets før det da sendes ut til en SOAR server.

VMer:
- LABFW01  pfSence
- LABPC01  Win11 Klient
- LABKS01  k3s med splunk operator
- LABDC01  Domenekontroller 
