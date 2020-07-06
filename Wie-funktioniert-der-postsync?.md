# Der Postsync-Mechanismus

Ein Teil des synchronisierten Starts durch LINBO ist der Aufruf individueller Skripte, der sogenannten postsync-Skripte.

Das Postsync-Skript hat denselben Namen wie das CLOOP-Image mit der Endung `.postsync` statt `.cloop`

Es wurde ein [universelles Postsync-Skript](https://github.com/linuxmuster/linuxmuster-client-servertools/blob/v7/usr/lib/linuxmuster-client-servertools/generic.postsync
) erstellt, dessen Verwendung sehr empfohlen wird und das durch Verwendung des empfohlenen servertools auch automatisch an die richtige Stelle installiert wird.

## Das universelle Postsync-skript

- es kann eines pro CLOOP-Image bestehen
- loggt seine Aktionen in das Dateisystem des Clients nach `/mnt/var/log/postsync.log`.
- bestimmt die Rechnergruppe des Clients
- versucht, den Raum des Clients zu bestimmen
- definiert eine PATCHKLASSE, die normalerweise dem CLOOP-Namen entspricht 
- synchronisiert alle Dateien der Patchklasse aus dem Server-Verzeichnis `/srv/linbo/linuxmuster-client/PATCHKLASSE/` in den LINBO-Cache des Clients. Dabei müssen alle Dateien auf dem Server lesbar sein für den LINBO-User auf dem Server.
- synchronisiert alle Dateien aus dem LINBO-Cache des Clients in dessen Root-Verzeichnis des Zielsystems.
- bei der Synchronisation werden spezielle tar-PAkete entpackt und Dateien und tar-Pakete nach der Hierarchie
  - jeder Client
  - nur der Client dieses Raumes (wenn einer oben erkannt wurde)
  - nur der Client mit diesem Hostnamen
  aus dem CAche entpackt bzw. kopiert.
- es werden weitere postsync-Skripte aus einem Verzeichnis `postsync.d` nachgeladen (`source`) und dadurch ausgeführt.
- zuletzt wird im Client verschiedene Zustände in Dateien hinterlassen
  - `/.linbo` im Client enthält den Namen des CLOOPs
  - `/.hostgroup` im Client enthält den Namen der Rechnergruppe
  - `/.description` im Client enthält die Beschreibung des CLOOPs aus dessen `.desc`-Datei
  - `/.lastsync` enthält den Zeitstempel, wann dieser Client zuletzt synchronisiert wurde

