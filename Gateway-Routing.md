# Grundsätze des Routings auf den Gates

## Datenquellen / -ziel

Konzeptionell können wir 5 verschiedene Datenquellen unterscheiden. Jede Datenquelle kann genauso Datenziel sein.

1. Gate-Server itself
1. Internet (eth0) [catch all]
1. Freifunk-Wolken (wiBR,mzBR)
1. andere FF-Communities (icVPN)
1. Tunnel (exitVPN) [catch all]

## Gewünschtes Routing

Unter Verwendung der obigen Nummern steht hier, welche Datenflüsse wir wollen:
* 1 -> 1,2,3,4
* 2 -> 1
* 3 -> 1,3,4,5
* 4 -> 1,3 - x
* 5 -> 3 - x

"x" steht Ablehnung des Routings, wenn das Paket nicht für die vorgenannten Ziele bestimmt ist.

Gegenprobe ( = Datenflüsse die wir auf keinen Fall wollen):
* 1 nicht-> 5
* 2 nicht-> 2,3,4,5
* 3 nicht-> 2
* 4 nicht-> 2,4,5
* 5 nicht-> 1,2,4,5

## Tabelle

|                 | itself 1 | extern 2 | bridges 3 | intercity 4 | exitvpn 5 |
| --------------- | -------- | -------- | --------- | ----------- | --------- |
| **itself**    1 | >        | >        | >         | >           | x         |
| **extern**    2 | >        | x        | x         | x           | x         |
| **bridges**   3 | >        | x        | >         | >           | >         |
| **intercity** 4 | >        | x        | >         | x           | x         |
| **exitvpn**   5 | x        | x        | >         | x           | x         |
