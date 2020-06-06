## Daten, die auf dem eigenen lokalen linuxmuster.net Server liegen

Im Paket linuxmuster-client-servertools sind einige Vorlagen und das generische Postsync-Skript enthalten.

```
/etc
/etc/linuxmuster
/etc/linuxmuster/client-servertools.conf
/usr
/usr/lib
/usr/lib/linuxmuster-client-servertools
/usr/lib/linuxmuster-client-servertools/generic.postsync
/usr/lib/linuxmuster-client-servertools/generic.postsync.d
/usr/lib/linuxmuster-client-servertools/generic.postsync.d/00-lcst-fix-initrd
/usr/lib/linuxmuster-client-servertools/generic.postsync.d/01-lcst-setlocalpasswords
/usr/lib/linuxmuster-client-servertools/generic.postsync.d/02-lcst-patch-sshd-config
/usr/lib/linuxmuster-client-servertools/generic.postsync.d/03-lcst-fix-fstab
/usr/lib/linuxmuster-client-servertools/generic.postsync.d/04-lcst-generate-hosts
/usr/lib/linuxmuster-client-servertools/generic.postsync.d/09-lcst-fix-permissions
/usr/lib/linuxmuster-client-servertools/postsync.data.d
/usr/lib/linuxmuster-client-servertools/postsync.data.d/etc_fstab
/usr/lib/linuxmuster-client-servertools/postsync.data.d/etc_hosts
/usr/lib/linuxmuster-client-servertools/postsync.data.d/etc_ssh_sshd_config
/usr/lib/linuxmuster-client-servertools/postsync.data.d/etc_systemd_timesyncd.conf
/usr/sbin
/usr/sbin/linuxmuster-client
/usr/sbin/linuxmuster-mcpfd
/usr/share
/usr/share/doc
/usr/share/doc/linuxmuster-client-servertools
/usr/share/doc/linuxmuster-client-servertools/changelog.gz
/usr/share/doc/linuxmuster-client-servertools/copyright
/usr/share/linuxmuster-client-servertools
/usr/share/linuxmuster-client-servertools/cloop-signing-key.gpg.pub
/usr/share/linuxmuster-client-servertools/examples
/usr/share/linuxmuster-client-servertools/examples/10-local-example-fix-cups-client
/usr/share/linuxmuster-client-servertools/examples/10-local-example-fix-permissions
/usr/share/linuxmuster-client-servertools/functions.inc
/var
/var/cache
/var/cache/linuxmuster
/var/cache/linuxmuster/client-servertools
```

Within the tar.bz2 files there are commonly the following files:

start.conf.hwclass
cloopname.cloop.info
cloopname.cloop.desc
cloopname.cloop
linuxmuster-client/

where cloopname is the same as hwclass for easy handling. Within the folder linuxmuster-client there are commonly the following files, which have some installation-specific variables (or should be regenerated after download):

linuxmuster-client/patchclass/common/root/.ssh/authorized_keys  (empty, will be generated)
linuxmuster-client/patchclass/common/etc/ssh/sshd_config (SERVERIP)
linuxmuster-client/patchclass/common/passwords (empty, will be generated)
linuxmuster-client/patchclass/common/etc/hosts (SERVERIP, SERVERNAME, DOMAINNAME)
linuxmuster-client/patchclass/common/etc/fstab (partitions)
linuxmuster-client/patchclass/common/etc/systemd/timesyncd.conf (SERVERIP)
linuxmuster-client/patchclass/common/postsync.d/

which are configured either once from the linuxmuster-client script (authorized_keys, sshd_config) or on every synchronisation using the postsync of LINBO (/etc/hosts, /etc/fstab).

Furthermore, there are commonly used postsync-scripts in linuxmuster-client/patchclass/common/postsync.d/

01-lcst-setlocalpasswords
##02-lcst-patch-sshd-config - obsolete, done by linuxmuster-client
03-lcst-fix-fstab
04-lcst-generate-hosts
09-lcst-fix-permissions

Those filenames speak for themselves. The last one fixes permissions on usual files that are critical for a linux system to work, e.g. /etc/shadow

All of this manipulated data is quite generic across several linux-flavours. Thus the chances are high that a cloop-creator does not have to edit those files.