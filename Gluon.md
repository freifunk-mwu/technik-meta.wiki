# Gluon
Gluon entstand in Lübeck aus dem Bedarf heraus, einheitliche OpenWRT-Images für Freifunk-Nutzer herauszugeben, die bereits vorkonfiguriert und mit allen Packages versehen waren.

Da es nicht nur in Lübeck Freifunk gibt, wurden alle Elemente zusammen getragen, modularisiert, und für alle Freifunk-Communities veröffentlicht. *Vielen Dank!*

Es ist ein Aufsatz, der den normalen OpenWRT Source Code hernimmt, patcht, und anhand der Konfiguration alles zurechtrückt um den OpenWRT-Bauprozess für einen Satz unterstützter Router-Modelle zu starten. Dabei können dem OpenWRT noch weitere Pakete untergeschoben werden.

Heraus fallen fertige Images, vorkonfiguriert, nur noch installieren. Bonus: Die Images werden noch fein mit elliptischen Kurven signiert, um ein automatisches Updaten zu ermöglichen (Autoupdater ist ein Standard Gluon-Paket für OpenWRT)

## Hintergrund zu Gluon
Ein bisschen zu den Anfängen von Gluon und viel mehr zum technischen Hintergrund kann man unter folgenden Links erfahren:
* http://luebeck.freifunk.net/wiki/gluon (http://luebeck.freifunk.net/wiki/Firmware)
* http://luebeck.freifunk.net/wiki/fastd-schlusselverwaltung
* http://nilsschneider.net/2012/12/24/openwrt-autoupdater.html
* http://nilsschneider.net/2013/02/17/fastd-tutorial.html

## Links & Dokumentation

* Gluon Code: https://github.com/freifunk-gluon/gluon
* Gluon Pakete: https://github.com/freifunk-gluon/packages
* Gluon Konfiguration (site.conf) https://github.com/freifunk-gluon/site-ffhl (Lübeck)
* Dokumentation: http://gluon.readthedocs.org/

## Gluon auf der Node

Für Mainz und Wiesbaden nutzen wir den unveränderten Quellcode, frisch aus Lübeck.

* site.conf: https://github.com/freifunk-mwu/site-ffmz
* packages: https://github.com/freifunk-mwu/gluon-plus

Gebaut wird mit [FFctl](http://ffctl.readthedocs.org/)

## Gluon auf dem Server

Eine Übersicht was nötig ist, um ein Gateway für Gluon aufzusetzen findet man unter [Konfiguration](Konfiguration), laufende Systeme unter [Server](Server).

Wie man ein Gateway aufsetzt wird in diesem Repo hier unter [/gluon_gateway_doku](https://github.com/freifunk-mwu/technik-meta/tree/master/gluon_gateway_doku) beschrieben.

## Gluon Migration

Wie kommen wir zu Gluon (grob)

![Gluon Milestones](https://wiki.freifunk-mainz.de/wiki/images/d/df/Gluon-Milestones.svg)