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