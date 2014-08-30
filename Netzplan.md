# Netzplan

Freifunk Mainz & Freifunk Wiesbaden sind TCP/IP-basierte Netzwerke. Deshalb haben die beteiligten Computer (Clientes, Gates und die Knoten) jeweils IP-Adressen, die eindeutig sein müssen.

Wird (z. B. aus Versehen) eine Adresse mehrfach verwendet, so führt das zu Problemen im Betrieb.

Andererseits müssen alle Adressen im *Freifunk Mainz* oder *Freifunk Wiesbaden* zum dem selben Adressbereich, sowie zum selben Netz gehören.


# IPv4

Wir haben folgende Bereiche zugewiesen bekommen:

* Mainz:
    * **10.37.0.0/16**
* Wiesbaden:
    * **10.56.0.0/16**

Datenpakete aus diesen Adressbereichen werden innerhalb des Freifunks vermittelt, im großen weiten Internet aber nicht geroutet. (Hintergrundinformationen dazu gibt es [hier](http://de.wikipedia.org/wiki/Private_IP-Adresse#Adressbereiche).)

Unser großes 10.X.0.0/16 (mit 65536 Adressen) teilen wir uns ein wenig ein:

10.X.0.0/16 wird nicht komplett genutzt, um in Zukunft noch was auf Halde zu haben. Wachsen ist immer einfacher als schrumpfen.

Wir nutzen von diesem Netz erstmal das untere Viertel: **10.X.0.0/18**

| Netz         | (bis)       |  Verwendung       | verteilt durch | status     |
| ------------ | ----------- | ----------------- | -------------- | ---------- |
| 10.X.0.0/24  | 10.X.0.255  | Gateways          | fix            | in Betrieb |
| 10.X.1.0/24  | 10.X.1.255  | -                 | -              | frei       |
| 10.X.2.0/24  | 10.X.2.255  | -                 | -              | frei       |
| 10.X.3.0/24  | 10.X.3.255  | -                 | -              | frei       |
| 10.X.4.0/22  | 10.X.7.255  | User Services     | fix            | in Betrieb |
| 10.X.8.0/22  | 10.X.15.255 | -                 | -              | frei       |
| 10.X.16.0/20 | 10.X.31.255 | Client DHCP-Range | Lotuswurzel    | in Betrieb |
| 10.X.32.0/20 | 10.X.47.255 | Client DHCP-Range | Spinat         | in Betrieb |
| 10.X.48.0/20 | 10.X.63.254 | Client DHCP-Range | Hinterschinken | in Betrieb |


# MAC Adressen

MAC-Adressen für Gateways werden aus der IPv4 Adresse errechnet:

Privates Prefix: (02:00:) + IPv4-Adresse in hexadezimal.

* Beispiele (für Mainz):
  * 10.37.0.1 -> 02:00:0a:25:00:01
  * 10.37.23.42 -> 02:00:0a:25:17:2a
  * 10.37.254.2 -> 02:00:0a:25:fe:02
* Beispiele (für Wiesbaden):
  * 10.56.0.1 -> 02:00:0a:38:00:01
  * 10.56.23.42 -> 02:00:0a:38:17:2a
  * 10.56.254.2 -> 02:00:0a:38:fe:02

Wer zu faul zum rechnen ist, darf auch gerne den [IP2MAC-Konverter](http://www.freifunk-mainz.de/mac.html) nutzen.


# Next Node Adressen
Die Next Node Adressen sind dafür da, um sich im Fehler- oder Troublehootingfall mit einem Freifunk Knoten zu verbinden.

Diese Adressen sind auf jedem Knoten gleich. Der Freifunker muss sich nur diese Adresse(n) merken und seine Netzwerkkarte für ein Subnetz konfigurieren, in dem diese Adresse(n) liegt.

Wir nutzen dazu die jeweils niedrigsten Adressen

* Mainz:
    * IPv4: **10.37.0.1**
    * IPv6: **fd37:b4dc:4b1e::1**
* Wiesbaden:
    * IPv4: **10.56.0.1**
    * IPv6: **fd56:b4dc:4b1e::1**

# IPv6

Wir nutzen das [IPv6 ULA Prefix](http://de.wikipedia.org/wiki/IPv6#Unique_Local_Unicast) **fdXX:b4dc:4b1e::/48**

Dieses ist bei [SixXS](https://www.sixxs.net/) an zentraler Stelle registriert, siehe [fd37:b4dc:4b1e::/48](https://www.sixxs.net/tools/whois/?fd37:b4dc:4b1e::/48) oder [fd56:b4dc:4b1e::/48](https://www.sixxs.net/tools/whois/?fd56:b4dc:4b1e::/48)

IPv6 Subnetze haben immer eine Prefix-Länge von 64 Bit. Durch das /48 Subnetz stehen uns also 2^16 = 65536 /64 IPv6 Subnetze zur Verfügung.

Fürs erste wird allein dieses IPv6 Subnetz verwendet: **fdXX:b4dc:4b1e:0000::/64** (abgekürzt: **fdXX:b4dc:4b1e::/64**, siehe [Adress Notation](http://de.wikipedia.org/wiki/IPv6#Adressnotation))

Die statischen IPv6 Adressen der Gateways setzen sich wie folgt zusammen:

Range-Prefix + IPv4 Adresse in hexadezimal aka. Range-Prefix + MAC-Adresse (mit entsprechend verschobenen Doppelpunkten).

* Beispiele (für Mainz):
  * gate02 -> fd37:b4dc:4b1e::0a25:0002/64
  * gate05 -> fd37:b4dc:4b1e::0a25:0005/64
* Beispiele (für Wiesbaden, abgekürzt):
  * gate02 -> fd56:b4dc:4b1e::a38:2/64
  * gate23 -> fd56:b4dc:4b1e::a38:17/64


