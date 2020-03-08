Welcome to the linuxmuster-client-servertools wiki!

The purpose of this repository is a to create a debian package "linuxmuster-client-servertools" to be installed in an linuxmuster.net environment. It contains some tools and some data to easily manipulate linuxclients distributed with linbo.


### data on the download-server
The files on the server are of the form:
```
https://download.linuxmuster.net/client-cloops/v7/hwclass/hwclass-clpkg.tar.bz2
https://download.linuxmuster.net/client-cloops/v7/hwclass/hwclass-clpkg.meta
```
The file ``meta`` contains information about the package as well as an md5-hash-sum about the tar-archive.

### local data, when downloaded and extracted

Within the tar.bz2 files there are commonly the following files:
```
start.conf.hwclass
cloopname.cloop.info
cloopname.cloop.desc
cloopname.cloop
linuxmuster-client/
```
where ``cloopname`` is the same as ``hwclass`` for easy handling.
Within the folder ``linuxmuster-client`` there are commonly the following files, which have some installation-specific variables (or should be regenerated after download):
```
linuxmuster-client/patchclass/common/root/.ssh/authorized_keys  (empty, will be generated)
linuxmuster-client/patchclass/common/etc/ssh/sshd_config (SERVERIP)
linuxmuster-client/patchclass/common/passwords (empty, will be generated)
linuxmuster-client/patchclass/common/etc/hosts (SERVERIP, SERVERNAME, DOMAINNAME)
linuxmuster-client/patchclass/common/etc/fstab (partitions)
linuxmuster-client/patchclass/common/etc/systemd/timesyncd.conf (SERVERIP)
linuxmuster-client/patchclass/common/postsync.d/
```
which are configured either once from the linuxmuster-client script (``authorized_keys, sshd_config``) or on every synchronisation using the postsync of LINBO (``/etc/hosts, /etc/fstab``).

Furthermore, there are commonly used postsync-scripts in ``linuxmuster-client/patchclass/common/postsync.d/``
```
01-lcst-setlocalpasswords
##02-lcst-patch-sshd-config - obsolete, done by linuxmuster-client
03-lcst-fix-fstab
04-lcst-generate-hosts
05-lcst-fix-timesyncd - obsolete, done by linuxmuster-client
09-lcst-fix-permissions
```
Those filenames speak for themselves. The last one fixes permissions on usual files that are critical for a linux system to work, e.g. ``/etc/shadow``

All of this manipulated data is quite generic across several linux-flavours. Thus the chances are high that a cloop-creator does not have to edit those files.

## linuxmuster-client

This tool downloads, extracts and copies a linuxclient-cloop from the server and configures the postsync procedure, so that the contained Linux can easily be installed on a client.

### configuration
``/etc/linuxmuster/client-servertools.conf``

### commands
#### list-available (-l)
show all packages that can be downloaded from the server

#### auto (-a auto, -a get-cloop, -a configure, -a set-postsync-pass)
downloads the two files, verifies the archive integrity, unpacks it, copy the data to its final destination (-a get-cloop) and configures the corresponding hardware class / patchclass (-a configure). Sets the password-file for the linuxadmin in the client (-a set-postsync-pass)

### additional data (date: 8.3.2020)
```
etc/cups/client.conf
etc/linuxmuster-client/onboot.d/01_wol.sh
```
those files might end up being delivered by linuxmuster-client-adsso on the client in the future.

## linuxmuster-mcpfd (make-client-package-for-download)
create a package from your linuxclient-configuration.

#### Example explained:
```
linuxmuster-mcpfd -s start.conf.manjaro32 -t manjaro_32bit -i "Mein 32bit Manjaro Dez 2019"
Information:
 Cloop name:     manjaro32-1119.cloop -> manjaro_32bit.cloop
 Hardware class: manjaro32 -> manjaro_32bit
 Patchclass:     manjaro -> manjaro_32bit
 start.conf:     start.conf.manjaro32 -> start.conf.manjaro_32bit
 Dir that will be packaged: /srv/linbo/linuxmuster-client/manjaro/
 Additional Information: Mein 32bit Manjaro Dez 2019
 Do you want to continue (may take a while) [Y/n]
Creating package...
 Adding start.conf.manjaro32 to package as start.conf.manjaro_32bit
 Renaming cloop in start.conf.manjaro_32bit to manjaro_32bit.cloop
 Adding manjaro32-1119.cloop to package as manjaro_32bit.cloop
 Adding manjaro32-1119.cloop.info to package as manjaro_32bit.cloop.info
 Adding manjaro32-1119.cloop.desc to package as manjaro_32bit.cloop.desc
 Adding patchfiles to package
 Emptying linuxmuster-client/manjaro_32bit/common/root/.ssh/authorized_keys
 Create tar-package
 Calculate package hash
 Add Name and information
done.

You might want to add some version information in the file /srv/linbo/manjaro_32bit.clpkg.meta.
Lines should begin with #

To publish this cloop to the community, provide the files

  /srv/linbo/manjaro_32bit.clpkg.tar.bz2
  /srv/linbo/manjaro_32bit.clpkg.meta

to a maintainer who has write access to the download server.

```
* Hardwareclass, patchclass and name of the cloop will all be converted to the given targetname ``-t targetname``. 
* only relevant files will be added: *macct-file does not make sense to pack and roll out.
* The maintainer of this Cloop-Package is supposed to ship relevant files in the postsyncdir **and** the corresponding postsync.d-files if needed.
* If generic postsync.d-files are shipped with, the command linuxmuster-client will overwrite (and backup) them, thus rather write an issue here in github instead of shipping a custom xx-lcst-yyy file with your cloop-package.