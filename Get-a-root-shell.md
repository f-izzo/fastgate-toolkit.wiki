## Enable SSH and Telnet daemons on local network
This enables the daemons using NVRAM variables, you will lose access if you reset the router.

### Using the new Python tool (please test)
You need Python, either 2 or 3.

See the project page: [Depau/fastgate-python](https://github.com/Depau/fastgate-python#installation)

## Make them persistent
1. Remount root filesystem read-write
    ```sh
    mkdir /tmp/ubifs
    /statusapi/bin/mount -o remount,rw /
    /statusapi/bin/mount -t ubifs ubi0:rootfs_ubifs /tmp/ubifs
    ```
    The complicated mount is required because a `tmpfs` is mounted on top of /etc and changes are discarded on reboot.
1. Push [`sshd.sh`](https://raw.githubusercontent.com/Nimayer/fastgate-toolkit/master/sshd.sh) to the gateway (i.e. with an HTTP server or a USB drive)
1.
    ```sh
    cp sshd.sh /tmp/ubifs/etc/init.d/
    chmod 755 /tmp/ubifs/etc/init.d/sshd.sh
    cd /tmp/ubifs/etc/rc3.d/
    ln -s ../init.d/sshd.sh S99ssh
    ```
1. Remount filesystem read-only
    ```sh
    /statusapi/bin/umount /tmp/ubifs
    /statusapi/bin/mount -o remount,ro /
    ```
1. Reboot.

# How it works
## Shell injection

Our friends at Fastweb thought using a shell to check the web administration panel password was a good idea.
> _The web server is running as root, what could possibly go wrong?_

[![Shell injection vulnerable code screenshot](https://s7.postimg.cc/kdq2cxmtn/Screenshot_from_2018-04-13_02-05-24.jpg)](https://postimg.cc/image/nkklwk79j/)

### Try it yourself

1. Go to the gateway's [admin panel](http://192.168.1.254).
1. Use whatever username you like.
1. Type `'; reboot #` in the password field.
1. Press `Login`

Yeah, the password is wrong.