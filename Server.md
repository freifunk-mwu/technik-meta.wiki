#Server


Freifunk in Mainz, Wiesbaden & Umgebung wird auf verschiedenen Servern betrieben:

##Freifunk Gateways

### *Gate02* - Hartwurstsuppe
Server vom Freifunk Mainz e.V. - Verantwortlich: Roy Kabel (todo!)

Bestellt, bereit, noch nicht installiert.

* Verwendungszweck:
    * Standard Gluon Gate
    * DNS Master für Freifunk interne DNS Zonen:
        * ffmz.org
        * ffwi.org
* Hardware:
    * Root-Server Eco XS
    * 2x CPU 1.5 GHz AMD - 2GB Ram
    * 100Mbit/s - ca. 5TB/Monat frei
    * 2x 80GB

### *Gate??* - Popcorn
Server vom CCCMZ e.V. für Wiesbaden - Verantwortlich: Roy Kabel (todo!)

Geplant, beantragt.

* Verwendungszweck:
    * Standard Gluon Gate

### *Gate05* - Hinterschinken
Privater Server - Verantwortlich: Spky

* Verwendungszweck:
    * Standard Gluon Gate
* Extern:
    * 94.23.58.68
    * 2001:41d0:2:3b44::1
    * ns3095578.ip-94-23-58.eu
    * ssh port 23
* Hostname:
    * [hinterschinken.freifunk-wiesbaden.de](http://hinterschinken.freifunk-wiesbaden.de/)
* fastd:
    * 10.37.0.5 - fd37:b4dc:4b1e::a25:5 port 10037
    * 10.56.0.5 - fd56:b4dc:4b1e::a38:5 port 10056
* icvpn:
    * ic-mainz1.freifunk-mainz.de:10655 
* Hardware:
    * Intel x86 Atom in Roubaix (Frankreich)
    * 2x CPU 1.8 GHz - 2GB Ram
    * 100Mbit/s - ca. 5TB/Monat frei

### *Gate07* - Spinat
Privater Server - Verantwortlich: Ungenannter

* Verwendungszweck:
    * Standard Gluon Gate
* Extern:
    *
    * ssh port 10001
* Hostname:
    * [spinat.freifunk-wiesbaden.de](http://spinat.freifunk-wiesbaden.de/)
* fastd:
    * 10.37.0.7 - fd37:b4dc:4b1e::a25:7 port 10037
    * 10.56.0.7 - fd56:b4dc:4b1e::a38:7 port 10056
* icvpn:
    * ic-mainz2.freifunk-mainz.de:10655
* Hardware:
    * KVM-Instanz zuhause bei Ungenannter
    * 0.00001Mbit/s ;)

### *Gate23* - Lotuswurzel
Privater Server - Verantwortlich: Kokel

* Verwendungszweck:
    * Standard Gluon Gate
* Extern:
    * 176.9.204.70
        * Reverse-DNS: lotuswurzel.freifunk-wiesbaden.de
    * 2a01:4f8:150:8570::2
        * Reverse-DNS: lotuswurzel.freifunk-wiesbaden.de
* Hostname:
    * [lotuswurzel.freifunk-wiesbaden.de](http://lotuswurzel.freifunk-wiesbaden.de/)
* fastd:
    * 10.37.0.23 - fd37:b4dc:4b1e::a25:17 port 10037
    * 10.56.0.23 - fd56:b4dc:4b1e::a38:17 port 10056
* icvpn:
    * ic-wiesbaden1.freifunk-wiesbaden.de:10655 
* Hardware:
    * KVM-Instanz auf VM auf EX4 (Hetzner) in Nürnberg
    * 2x CPU - 1GB Ram
    * 1000Mbit/s - 20TB ausgehender Traffic/Monat
      * Bei Überschreitung Reduzierung von 1GBit/s auf 10MBit/s

##Weitere Server

### Linse
Privater Server - Verantwortlich: Kokel

Verwendungszweck:
* Hidden Primary für öffentliche DNS Zonen:
    * freifunk-mainz.de
    * freifunk-wiesbaden.de
    * ffmz.org
    * ffwi.org
* Extern:
    * 176.9.211.141
        * Reverse-DNS: linse.freifunk-wiesbaden.de
    * 2a01:4f8:150:8541::b4dc:4b1e
        * Reverse-DNS: linse.freifunk-wiesbaden.de
* Hostname:
    * linse.freifunk-wiesbaden.de

### Pudding
Privater Server - Verantwortlich: Spky (& Maesto)

Verwendungszweck: Build-Server

* Extern:
    * morgo.igeh.me
    * ssh port 2323
    * mosh ports von 2222 bis 2225


##Legacy Gateways

### *Gate02* - ?!?
Privater Server - Verantwortlich: Moritz

Momentan das Haupt Gateway für Mainz.

* Hostname:
    * [gate2.freifunk-mainz.de](http://gate2.freifunk-mainz.de/)
* Hardware:
    * KVM-Instanz auf VM auf ?? (Hetzner) in ?
    * 6x CPU 2.6 Ghz - 1.5 GB Ram

### *Gate??* - Mettigel
Privater Server - Verantwortlich: Sebastian
