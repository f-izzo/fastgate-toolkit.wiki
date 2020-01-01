# Note
The exploit only worked in Askey FastGates and it has been fixed in later firmware versions.
Also, the `sh` command in the `st_shell` has been removed. There are ways around this but we decided not to publish the newer exploits. It's fairly easy to find them if you reverse-engineer the binaries.

## Enable SSH and Telnet daemons on local network
This enables the daemons using NVRAM variables, you will lose access if you reset the router.

### Using the new Python tool (please test)
You need Python, either 2 or 3.

It does not work any more with newer versions of the firmware.

See the project page: [Depau/fastgate-python](https://github.com/Depau/fastgate-python#installation)

## Make it persistent

This prevents the exploit from being removed when the NVRAM is reset (i.e. when you press the reset button). Note that changes to `/etc` are overwritten by firmware upgrades.

1. Remount root filesystem read-write: see [wiki page](https://github.com/Nimayer/fastgate-toolkit/wiki/Make-persistent-changes-to-filesystem)
1. Push [`sshd.sh`](https://raw.githubusercontent.com/Nimayer/fastgate-toolkit/master/sshd.sh) to the gateway (i.e. with an HTTP server or a USB drive, see [Getting files into the gateway](https://github.com/Nimayer/fastgate-toolkit/wiki/Getting-files-into-the-gateway))
1. Copy the init script and enable it
    ```sh
    cp sshd.sh /tmp/ubifs/etc/init.d/
    chmod 755 /tmp/ubifs/etc/init.d/sshd.sh
    cd /tmp/ubifs/etc/rc3.d/
    ln -s ../init.d/sshd.sh S99ssh
    ```
1. Remount filesystem read-only: see [wiki page](https://github.com/Nimayer/fastgate-toolkit/wiki/Make-persistent-changes-to-filesystem#unmount-and-finalize-changes)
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