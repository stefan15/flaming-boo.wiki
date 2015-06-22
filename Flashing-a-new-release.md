# Flashen von flaming-boo OpenTx unter Windows

Am einfachsten ist es wenn du erst die Voraussetzungen checkst:

##1. Voraussetzungen

* STM32 BOOTLOADER Treiber installiert (nicht immer von nöten)
* OpenTx Companion 2.0 oder neuer installiert
* Ein USB Kabel für den Anschluss der Taranis an den Computer

## 2. Download der neuen Firmware
Benötigt wird die Binärdatei *.bin.
Die neueste Version ist stets unter den Releases zu finden.
* https://github.com/stefan15/flaming-boo/releases

Benötigt wird die Binärdatei *.bin

## 3. Verbinden der Taranis mit Companion
1. Die Trimmtaster für Quer- und Seitenruder nach innen drücken und den Sender einschalten
2. Es sollte ein Bootloader-Menü erscheinen
3. USB-Kabel sowohl mit der Taranis als auch mit dem Computer verbinden
4. Die Companion Software starten

## 4. Backup erstellen
* Unter Read/Write die FIRMWARE & den EEPROM vom Sender abspeichern, dies ist ein Backup

## 5. Die neue Firmware flashen
* Unter Read/Write auf Firmware schreiben gehen & die runtergeladene Datei wählen
* Die Informationen flashen
* Den Sender neustarten

##6 Fertig!

Bei Problemen bitte eine Issue eröffnen!