Getting libraries
-------------------------------

```
mk-sbuild --arch=armhf --debootstrap-mirror=http://archive.raspbian.org/raspbian jessie --debootstrap-no-check-gpg --name=rpi --debootstrap-include=tar,wget,git,autoconf,libtool,build-essential,python-dev,python-boto,libcurl4-nss-dev,libsasl2-dev,libsasl2-modules,maven,libapr1-dev,libsvn-dev,automake,libz-dev
```

# Getting source
```
git clone git://git.apache.org/mesos.git -b 1.0.0 --depth 1
```

Cross compiling
-----------------------

# Tools

```
https://github.com/raspberrypi/tools
```

```
Done building rpi-armhf.

 To CHANGE the golden image: sudo schroot -c source:rpi-armhf -u root
 To ENTER an image snapshot: schroot -c rpi-armhf
 To BUILD within a snapshot: sbuild -A -d rpi-armhf PACKAGE*.dsc
 To BUILD for : sbuild -A -d rpi-armhf --host  PACKAGE*.dsc
```

`/var/lib/schroot/chroots/jessie-armhf` is directory

# Configure

```
PATH=$PATH:$HOME/src/rpi-tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin ../configure --host=arm-linux-gnueabihf --disable-java --disable-python --prefix=/usr/local/arm-linux-gnueabihf
```


Resources
---------------
http://blog.haosdent.me/2016/04/24/mesos-on-arm/