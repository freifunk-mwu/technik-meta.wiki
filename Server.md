#Server

Freifunk in Mainz, Wiesbaden & Umgebung wird auf verschiedenen Servern betrieben:

##Freifunk Gateways

### *Gate07* - Spinat
Server vom Freifunk Mainz e.V. - Verantwortlich: Knirps

* Verwendungszweck:
    * Standard Gluon Gate
* Extern:
    * 89.238.67.196
    * 2a00:1828:2000:182::2
* Hostname:
    * spinat.freifunk-mwu.de
* fastd:
    * 10.37.0.7 - fd37:b4dc:4b1e::a25:7 port 10037
    * 10.56.0.7 - fd56:b4dc:4b1e::a38:7 port 10056
* icvpn:
    * ic-mainz2.freifunk-mainz.de:10655
* Hardware:
    * Root-Server Eco XS
    * 2x CPU 1.5 GHz AMD - 2GB Ram
    * 100Mbit/s - ca. 5TB/Monat frei
    * 2x 80GB

### *Gate23* - Lotuswurzel
Privater Server - Verantwortlich: Kokel

* Verwendungszweck:
    * Standard Gluon Gate
* Extern:
    * 144.76.209.100
        * Reverse-DNS: lotuswurzel.freifunk-mwu.de
    * 2a01:4f8:192:520::b4dc:4b1e
        * Reverse-DNS: lotuswurzel.freifunk-mwu.de
* Hostname:
    * lotuswurzel.freifunk-mwu.de
* fastd:
    * 10.37.0.23 - fd37:b4dc:4b1e::a25:17 port 10037
    * 10.56.0.23 - fd56:b4dc:4b1e::a38:17 port 10056
* icvpn:
    * ic-wiesbaden1.freifunk-wiesbaden.de:10655 
* Hardware:
    * KVM-Instanz auf VM auf ST34 (Hetzner) in Nürnberg
    * 4x CPU - 2GB Ram
    * 1000Mbit/s - 20TB ausgehender Traffic/Monat
      * Bei Überschreitung Reduzierung von 1GBit/s auf 10MBit/s

### *Gate231* - wasserfloh
Privater Server - Verantwortlich: prisma

* Verwendungszweck:
    * Standard Gluon Gate
* Extern:
    * 144.76.0.27 (nur via port forwarding erreichbar)
        * Reverse-DNS: mail.oimel.net
    * 2a01:4f8:192:520::b4dc:4b1e
        * Reverse-DNS: 
* Hostname:
    * wasserfloh.freifunk-mwu.de
* fastd:
    * 10.37.0.36 - fd37:b4dc:4b1e::a25:e7 port 10037
    * 10.56.0.36 - fd56:b4dc:4b1e::a38:e7 port 10056
* icvpn:
    * ic-mainz1.freifunk-mainz.de:10655 
* Hardware:
    * KVM-Instanz auf VM auf EX40 (Hetzner) in Falkenstein (rz19)
    * 2x CPU - 2GB Ram
    * 1000Mbit/s - 30TB ausgehender Traffic/Monat
    * Bei Überschreitung Reduzierung von 1GBit/s auf 10MBit/s


### *Gate42* - Parmesan
Privater Server - Verantwortlich: Knirps

* Verwendungszweck:
    * Gluon Gate
    * direkter WLAN Link ins FF-Netz (Holzturm)
* Extern:
    * keine public IP
* Hostname:
    * keinen public dns namen
* fastd:
    * 10.37.0.42 - fd37:b4dc:4b1e::a25:a2 port 10037
    * 10.56.0.42 - fd56:b4dc:4b1e::a38:a2 port 10056
* icvpn:
    * kein icvpn
* Hardware:
    * Eigene Hardware im Master Gebäude Mainz
    * Intel Atom N2800 1,86 GHz - 2x Kerne + HT - 4GB Ram
    * 1Gbit/s - unlimitierter Traffic

##Weitere Server

### Aubergine
Privater Server - Verantwortlich: Kokel

* Verwendungszweck:
    * E-Mail Server
      * Weiterleitungen für:
        * freifunk-mwu.de
      * Relay für Freifunk Server
    * DNS Master (Hidden-Primary) für Freifunk interne DNS Zonen:
        * ffmz.org
          * bb.ffmz.org
          * user.ffmz.org
          * nodes.ffmz.org
        * 10.37.0.0/16
        * fd37::b4dc:4b1e::/64
        * ffwi.org
          * user.ffwi.org
          * nodes.ffwi.org
        * 10.56.0.0/16
        * fd56::b4dc:4b1e::/64
    * Web Server
      * ffmap-d3
      * meshviewer
      * interne Portale
* Extern:
    * 144.76.209.103
      * Reverse-DNS: aubergine.freifunk-mwu.de
    * 2a01:4f8:192:523::b4dc:4b1e
      * Reverse-DNS: aubergine.freifunk-mwu.de
* Intern:
    * 10.37.1.3 - fd37:b4dc:4b1e::a25:103
    * 10.56.1.3 - fd56:b4dc:4b1e::a38:103

### Linse
Privater Server - Verantwortlich: Kokel

Verwendungszweck:
* Hidden Primary für öffentliche DNS Zonen:
    * freifunk-mwu.de
    * freifunk-mainz.de
    * freifunk-wiesbaden.de
    * ffmz.org
    * ffwi.org
    * mainz.freifunk.net (delegiert von freifunk.net)
    * wiesbaden.freifunk.net (delegiert von freifunk.net)
* Extern:
    * 144.76.209.101
        * Reverse-DNS: linse.freifunk-mwu.de
    * 2a01:4f8:192:521::b4dc:4b1e
        * Reverse-DNS: linse.freifunk-mwu.de
* Hostname:
    * linse.freifunk-mwu.de

### Pudding
Privater Server - Verantwortlich: Spky (& Maesto)

Verwendungszweck: Build-Server

* Extern:
    * web.igeh.me
    * ssh port 2323
    * mosh ports von 2222 bis 2225

### Brokkoli
Privater Server - Verantwortlich: Kokel

* Verwendungszweck:
    * Monitoring (Check_MK - OMD)
* Extern:
    * brokkoli.freifunk-mwu.de
* Intern:
    * brokkoli.user.ffwi.org
    * 10.56.4.101 - fd56:b4dc:4b1e:0:5054:ff:fe57:5dea 

### *ServiceXXX* - Mettigel
Privater vServer - Verantwortlich: prisma

* Verwendungszweck: Webdevelopment ? Noch frei Ressourcen
* Extern:5.45.106.31
* Intern: (bis jetzt nicht im Batman)
    * 10.37.1.1 - fd37:b4dc:4b1e::a25:101
    * 10.56.1.1 - fd56:b4dc:4b1e::a38:101

* Hardware:
    * KVM-Instanz auf netcup Server
    * 1x CPU (E5645) - 1GB Ram
    * Traffic flatrate

##Legacy Gateways

### *Gate02* - ?!?
Privater Server - Verantwortlich: Moritz

Momentan das Haupt Gateway für Mainz.

* Hostname:
    * [gate2.freifunk-mainz.de](http://gate2.freifunk-mainz.de/)
* Hardware:
    * KVM-Instanz auf VM auf ?? (Hetzner) in ?
    * 6x CPU 2.6 Ghz - 1.5 GB Ram