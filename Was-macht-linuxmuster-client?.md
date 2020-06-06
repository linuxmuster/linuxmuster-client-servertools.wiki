# Der Befehl linuxmuster-client

```
Anwendung:
    /usr/sbin/linuxmuster-client list
         Liste alle zur Verfügung stehenden Cloop-Pakete auf.

    /usr/sbin/linuxmuster-client -r <remotename> download
         Lade folgendes Cloop-Paket herunter.

    /usr/sbin/linuxmuster-client [-f] [-p <pw>] [-l <localname>] -r <remotename> <configure|auto>
        -f   überschreibe alle Dateien und fahre mit dem Download fort, autobackup start.conf
        -p   Setze das Passwort des linuxadmin auf das angegebene oder auf das in /etc/linuxmuster/client-servertools.conf
        -l   Lokal wird genau wie im Paket start.conf.remotename, remotename.cloop und linuxmuster-client/remotename verwendet,
             außer es wird "-l" angegeben, dann wird localname überall verwendet.
        -r   remote cloop-name

        "configure" stellt etc/fstab, etc/hosts, etc/systemd/timesyncd.conf und /etc/ssh/sshd_config richtig ein und setzt danach das Passwort für linuxadmin

        "auto" lädt zusätzlich noch vorher das Paket herunter und räumt danach auf.

    /usr/sbin/linuxmuster-client [-p <pw>] -l <localname> setpw
        Setze das Passwort in der Patchklasse linuxmuster-client/localname wie in der Konfigurationsdatei oder <pw> wenn angegeben.

    /usr/sbin/linuxmuster-client -l <localname> cleanup
        Löscht ~-Dateien in der Patchklasse linuxmuster-client/localname
```

- Es werden beim Download die Daten in einem Cache-Verzeichnis heruntergeladen und entpackt.
- Es werden bei "auto" oder "configure" die wichtigsten Dateien erstellt, so dass das Cloop bei einem synchronisierten Start auch verwendbar ist, dazu gehört:
  - Erstellung einer Vorlage für `/etc/fstab`, die von LINBO beim Postsync dann auf die aktuelle Konfiguration angepasst wird (Stichwort: Root-Filesystem und Swap-Filesystem)
  - Erstellung einer Vorlage für `/etc/hosts`, die von LINBO beim postsync dann mit dem aktuellen hostnamen angepasst wird.
  - Erstellung einer `/etc/ssh/sshd_config`, die es gleich nach dem Booten erlaubt, dass man sich vom Server aus auf dem Client einloggt, inkl. kopieren der root-public-keys nach `/root/.ssh/authorized_keys` auf dem Client
  - Erstellung einer `/etc/systemd/timesyncd.conf` Konfiguration für die Zeitsynchronisation, so dass der Domänenbeitritt funktionieren wird.
  - Erstellung einer Datei `/etc/linuxmuster-client/server.network.settings`, die die wichtigsten Netzwerkparameter des Servers enthält.
- Daneben wird noch ein Passwort für linuxadmin gesetzt (der als lokaler User im Cloop vorausgesetzt wird)


### Aufräumen
Wer mit Download und Konfiguration zufrieden ist, kann das Cache-Verzeichnis aufräumen, um Platz zu sparen
```
rm -rf /var/cache/linuxmuster/client-servertools/hwclass
```
