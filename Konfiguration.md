# Konzeption

Zu den folgenden Themen gibt es konzeptionelle Überlegungen, die in die konkrete Konfiguration eingehen:

[Routing-Grundsätze](Routing-Grundsätze)

# Konvention

Wer ein weiteres Gate betreiben möchte, muss sich vor der Installation in einigen technischen Punkten mit der Admin-Gruppe abstimmen. Möglichst viele Informationen sollen auch auf dieser Wiki-Seite zu finden sein.

Am Besten wird der Gate-Betreiber gleich Teil des Admin-Teams :)

## Zugang

Alle Gates für Freifunk Mainz und Freifunk Wiesbaden müssen für alle Administratoren aus der Admin-Gruppe zugänglich sein.

Jeder Admin muss die Möglichkeit haben jederzeit an jeder Stelle jedes beliebige Problem fixen zu können (und zu dürfen). Die technischen Details zur Umsetzung sind der Admin-Gruppe bekannt.

## Namenskonvention

Jedes Gateway zieht sich eine *Nummer* < 255 von der sich die IPv4, IPv6 und die MAC-Adresse ableiten (siehe [Netzplan](Netzplan)).

Als *Hostname* kommt *"irgendwas mit Nahrung"* zum Einsatz :)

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

### DHCP für die Clients

Nodes, Clients und Gates sind über ein Layer-2-Netz miteinander verbunden (*B.A.T.M.A.N*, s. o.). [NB: Oben ist zu lesen, dass es zwei Layer-2-Netze gibt. Im Folgenden wird immer eines davon betrachtet; das andere funktioniert analog.]

Die Gates können also gut als DHCP-Server für die Clients herhalten.
Verfügbare IPv4-Ranges, aus denen der DHCP-Server vergeben darf, müssen innerhalb bzw. mit der Admin-Gruppe abgestimmt werden, und werden im [Netzplan festgehalten](Netzplan).

Hierfür wird **isc-dhcp-server** genutzt. Für das vorbereitende Ausrollen von IPv6 Adressen benötigen wir hier auch **radvd**.

### Übergang ins restliche Internet

Der Übergang ins Internet wird anonymisiert - im Falle von IPv4 ist das auch kaum anders zu realisieren, da die verwendeten Netze 10.37.0.0/16 und 10.56.0.0/16 im Internet nicht geroutet werden.

Zu diesem Zweck wird ein weiteres VPN zu einem Anbieter aufgebaut und aller Freifunk-Traffic dort entlang geschickt. Damit dies gelingt muss auch dem Gate, in Richtung des Anbieters auch ein NATing (masquerading) erfolgen. Zur besseren Administrierbarkeit wird jedes *B.A.T.M.A.N*-Interface noch in jeweils einer Netzwerk-Bridge gekapselt.

An dieser Stelle wird einiges an zusätzlicher Software gebraucht: **bridge-utils**, **iproute**, **iptables** & **openvpn**.

### Übergang zu anderen Freifunk-Communities (InterCityVPN)

Wie auch bei uns, so sind auch die IPv4-Netze der anderen Freifunk-Communities nicht über das restliche Internet zu erreichen.

Damit interne Dienste auch aus anderen Städten genutzt werden können, wurde das IC-VPN als Verbindung der Freifunk-Communities untereinander in's Leben gerufen.

Als Software benutzen wir hier **tinc** und **bird6**'.

## Anonymisierungdienst (Schweden/Niederlande)

Aller Traffic in Richtung Internet wird durch einen VPN-Tunnel nach Schweden oder in die Niederlande (ipredator.se, mullvad.net) getunnelt.

## Datenschutz auf dem Gateway

Unsere Gateways loggen keinen Traffic! 

Alles was existiert sind die zur Laufzeit benötigten Verbindungsdaten. DHCP-Leases, Batman Protokolldaten und die ARP-Tabelle.

Diese werden nur im Arbeitsspeicher vorgehalten, ist das Gateway aus (z.B. die Herren in Grün nehmen den Server mit), sind diese weg.


## Weitere Gateways
Gerne sollen weitere Gateways aufgesetzt werden. Redundanz schafft Vertrauen!

Wir stellen mit einem oder mehreren Gateways in Vereinshand eine Basisversorgung sicher.

Falls du noch Ressourcen und Zeit über hast, dann wende dich vertrauensvoll an unser Admin-Team.

# Konfiguration

Die aktuelle Konfiguration der Gates ist jederzeit [auf github zu finden](https://github.com/freifunk-mbu/gateway-configs).

Grundsätzlich dienen bei der Konfiguration eines neuen Gate die bekannten Konfiguration der bestehenden Gates als Vorbilder. Trotzdem werden hier wichtige Punkte explizit beschrieben und zusammengefasst.


# Installation

Wie man ein Gateway aufsetzt wird in diesem Repo hier unter [/gluon_gateway_doku](https://github.com/freifunk-mbu/technik-meta/tree/master/gluon_gateway_doku) beschrieben.

Besser lesbar unter [gluon-gateway-doku.readthedocs.org](http://gluon-gateway-doku.readthedocs.org/de/latest/) (oder [gluon-gateway-doku.rtfd.org](http://gluon-gateway-doku.rtfd.org/de/latest/)).

