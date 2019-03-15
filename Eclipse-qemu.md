
[https://github.com/gnu-mcu-eclipse/qemu/releases](https://github.com/gnu-mcu-eclipse/qemu/releases)

he GNU/Linux versions of GNU MCU Eclipse QEMU are packed as TGZ archives. Download the latest version named like:

    gnu-mcu-eclipse-qemu-2.8.0-4-20190211-0633-centos32.tgz
    gnu-mcu-eclipse-qemu-2.8.0-4-20190211-0633-centos64.tgz

As the name implies, these are CentOS tar.gz archives, but can be executed on most recent GNU/Linux distributions (they were tested on Debian, Ubuntu, Manjaro, SuSE and Fedora). Select the -centos64 file for 64-bit machines and the -centos32 file for 32-bit machines.

To install QEMU, unpack the archive and copy it to /${HOME}/opt/gnu-mcu-eclipse/qemu/${version}:

$ mkdir -p ${HOME}/opt
$ cd ${HOME}/opt
$ tar xvf ~/Downloads/gnu-mcu-eclipse-qemu-2.8.0-4-20190211-0633-centos64.tgz
$ chmod -R -w gnu-mcu-eclipse/qemu/2.8.0-4-20190211-0633

    Note: although perfectly possible to install QEMU in any folder, it is highly recommended to use this path, since by default the plug-in searches for the executable in this location.

To check if QEMU starts and is recent, use:

$ ${HOME}/opt/gnu-mcu-eclipse/qemu/2.8.0-4-20190211-0633/bin/qemu-system-gnuarmeclipse --version
GNU MCU Eclipse 64-bits QEMU emulator version 2.8.0-4 (v2.8.0-3-20180523-6-gee07085299-dirty)
Copyright (c) 2003-2016 Fabrice Bellard and the QEMU Project developers

