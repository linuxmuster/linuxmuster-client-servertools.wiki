## Daten, die auf dem eigenen lokalen linuxmuster.net Server liegen

### wichtige Daten im Paket
Im Paket linuxmuster-client-servertools sind einige Vorlagen und das generische Postsync-Skript enthalten.

- Die Konfigurationsdatei: 
  ```
  /etc/linuxmuster/client-servertools.conf
  ```
- die Vorlage des universellen, generischen Postsync-Skripts und der Postsync-skripte, die eingebunden werden:
  ```
  /usr/lib/linuxmuster-client-servertools/generic.postsync
  /usr/lib/linuxmuster-client-servertools/generic.postsync.d/
  ```
- ein paar wenige, systemkritische Daten, die zum ersten Start des linuxclients notwendig sind, deren Vorlagen hier liegen:
  ```
  /usr/lib/linuxmuster-client-servertools/postsync.data.d/*
  ```
- Das Cache-Verzeichnis, in dem der Download abgelegt wird:
  ```
  /var/cache/linuxmuster/client-servertools
  ```

