# Konzeption

Zu den folgenden Themen gibt es konzeptionelle Überlegungen, die in die konkrete Konfiguration eingehen:

[Routing-Grundsätze](Routing-Grundsätze)

# Konfiguration

Die aktuelle Konfiguration der Gates ist jederzeit [auf github zu finden](https://github.com/freifunk-mbu/gateway-configs).

Grundsätzlich dienen bei der Konfiguration eines neuen Gate die bekannten Konfiguration der bestehenden Gates als Vorbilder. Trotzdem werden hier wichtige Punkte explizit beschrieben und zusammengefasst.

# Konvention

Wer ein weiteres Gate betreiben möchte, muss sich vor der Installation in einigen technischen Punkten mit der Admin-Gruppe abstimmen. Möglichst viele Informationen sollen auch auf dieser Wiki-Seite zu finden sein.

Am Besten wird der Gate-Betreiber gleich Teil des Admin-Teams

## Zugang

Alle Gates für Freifunk Mainz und Freifunk Wiesbaden müssen für alle Administratoren aus der Admin-Gruppe zugänglich sein.

Jeder Admin muss die Möglichkeit haben jederzeit an jeder Stelle jedes beliebige Problem fixen zu können (und zu dürfen). Die technischen Details zur Umsetzung sind der Admin-Gruppe bekannt.

## Funktionen & dafür benötigte Software

Die Gates erfüllen innerhalb der Freifunk-Netze viele Funktionen, die hier beschrieben werden.

Momentan kommen auf allen Gateways eine Ubuntu Server 14.04 LTS Installation zum Einsatz. Jeweils angepasst auf die entsprechenden Plattformen (Direkt auf dem Host, oder als KVM-Instanz).

Für viele der Gate-Funktionen wird weitere Software benötigt, die größtenteils als Pakete aus den Ubuntu- und weiteren Repositories nachinstalliert werden kann.

### Verbindung der Teilwolken

Die Nodes bauen ihr Freifunk mit dem Mesh-Protokoll *B.A.T.M.A.N* selbständig auf.

Da das Netz aber noch nicht dicht genug ist, dass alle Nodes sich über ihre Funk-Interfaces erreichen können, helfen wir über eine VPN-Verbindung über das Internet nach, um einzelne Wolken zu überbrücken.

So wie über ihre Funk-Interfaces, sprechen die Nodes das *B.A.T.M.A.N* Protokoll auch über ihre VPN-Verbindungen.

Die Gates agieren als Fokuspunkte für dieses VPN. d.h. alle am VPN teilnehmenden Nodes verbinden sich zu den Gates und Nodes und Gates spannen so das VPN auf.

Alle Gates verbinden sich für das VPN auch vollständig untereinander. So entsteht eine Multi-Stern-Architektur. Alle Sternmittelpunkte sind untereinander voll vermascht.

Auf den Gates werden hierzu **fastd** sowie das Kernel Modul **batman_adv** in der Version 2014.2.0 benötigt.

### Mainz und Wiesbaden

*Freifunk Mainz* und *Freifunk Wiesbaden* werden als zwei getrennte Netze betrieben.

Das soll von Beginn an die Mesh-Wolken kleiner halten. Mesh-Protokolle skalieren nicht sehr gut, wenn viele Knoten teilnehmen. (Grenze ab ca. 200 Nodes)

Das bedeutet, dass es zwei *B.A.T.M.A.N* Wolken gibt, was wiederum bedeutet, dass es auch zwei **fastd** VPNs gibt.

Aus Gründen der Effizienz unterstützen die Gates aktuell jeweils beide Netze.

Sollten die Netze in Zukunft stark wachsen, könnten weitere Aufteilungen nötig werden.

# Installation

Wie man ein Gateway aufsetzt wird in diesem Repo hier unter [/gluon_gateway_doku](https://github.com/freifunk-mbu/technik-meta/tree/master/gluon_gateway_doku) beschrieben.

Besser lesbar unter [gluon-gateway-doku.readthedocs.org](http://gluon-gateway-doku.readthedocs.org/de/latest/) (oder [gluon-gateway-doku.rtfd.org](http://gluon-gateway-doku.rtfd.org/de/latest/)).
