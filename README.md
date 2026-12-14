<a href="https://nicoheublein.github.io/">
  <picture>
    <source media="(prefers-reduced-motion: no-preference)" srcset="werkbuch.gif">
    <img alt="Nico Heublein · IT-Systemelektronik (IHK) – mein Mini-PC und meine Projekte" src="werkbuch.png" width="100%">
  </picture>
</a>

Der Mini-PC oben ist mein Homeserver. Auf ihm läuft Debian. Hier probiere ich aus, wie ich Dienste in Docker betreibe und von unterwegs darauf zugreife.

Ich mache eine Umschulung zum **IT-Systemelektroniker**. Ab **14. Juni 2027** suche ich einen Betrieb für alle drei Praxisblöcke.

**[Portfolio mit Bildern ↗](https://nicoheublein.github.io/)** · [Praxiszeiten](https://nicoheublein.github.io/#praxis) · [Lernfelder](https://nicoheublein.github.io/#lernfelder)

## Datenrettung und Serverbetrieb

**[USB-Datenrettung unter Proxmox](https://nicoheublein.github.io/#p-datenrettung)**\
Für eine beschädigte 2-TB-Festplatte habe ich eine Linux-VM eingerichtet. Ich sichere die Daten Sektor für Sektor auf verschlüsseltem Speicher. Nach einer Unterbrechung kann ich an derselben Stelle weitermachen. Die Rettung läuft noch.

`Proxmox VE` `SystemRescue` `GNU ddrescue` `LUKS2` `Bash`

**[maKI Monitoring](https://nicoheublein.github.io/#p-monitoring)**\
Ein Raspberry Pi 2 mit 1 GB RAM überwacht zwei Proxmox-Server und weitere Netzwerkdienste. [Dokumentation (PDF)](https://nicoheublein.github.io/maki-monitoring-dokumentation.pdf)

`Raspberry Pi 2` `FastAPI` `Nginx` `SQLite` `Docker Compose`

**[USV im Serverprojekt](https://nicoheublein.github.io/#p-usv)**\
Im USV-Team habe ich daran mitgearbeitet, die Stromversorgung abzusichern und das kontrollierte Herunterfahren der Server zu dokumentieren.

`CyberPower-USV` `PowerPanel Business` `Linux` `SSH` `Shell`

## Netzwerkdienste und Webanwendungen

- **[Multitool](https://nicoheublein.github.io/#p-multitool)** – Dashboard für IT-Nachrichten, Wetter, Schultermine, Bewerber-Lounge und Dokumentationsarchiv. [Dokumentation (PDF)](https://nicoheublein.github.io/maki-multitool-dokumentation.pdf)\
  `Debian` `Proxmox` `Docker Compose` `Flask` `Caddy`
- **[Tafelstream](https://nicoheublein.github.io/#p-tafelstream)** – Konzept für die Übertragung digitaler Tafelinhalte per USB-Capture ins lokale Netzwerk. Die Wiedergabe erfolgt im Browser.\
  `Ubuntu Server` `FFmpeg` `MediaMTX` `WebRTC` `Docker Compose`

## Mein Heimnetz

- **[Debian-Homeserver](https://nicoheublein.github.io/#p-homeserver)** – Der Mini-PC aus dem Titelbild, mit und ohne Gehäusedeckel. Dazu meine Versuche mit Docker und Fernzugriff.
- **[Smart-Home-Leitstand R4](https://nicoheublein.github.io/#p-leitstand)** – Home Assistant unter Docker auf einem Mini-PC mit Debian. Der Leitstand zeigt Heizung, Raumklima und Stromverbrauch. Dabei nutze ich Bluetooth und Tailscale. [Technische Gesamtdokumentation (PDF)](https://nicoheublein.github.io/leitstand-dokumentation.pdf)

## Weitere private Projekte

- **[Kommandobrücke](https://nicoheublein.github.io/#p-kommandobruecke)** – Welche Dienste laufen auf meinem Homeserver und wie viel Arbeitsspeicher belegen sie?
- **[DokuPilot V2](https://nicoheublein.github.io/#p-dokupilot)** – Technische Dokumentationen schreiben und als PDF, DOCX, ODT oder HTML exportieren.
- **[Essensbegleiter](https://nicoheublein.github.io/#p-essensbegleiter)** – Rezepte sammeln, Mahlzeiten planen und die Einkaufsliste zusammenstellen.

[Bilder und Projektstände der drei Anwendungen ↗](https://nicoheublein.github.io/#weitere-projekte)
