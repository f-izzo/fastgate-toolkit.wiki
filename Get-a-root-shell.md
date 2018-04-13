## Enable SSH and Telnet daemons on local network
This enables the daemons using NVRAM variables, you will lose access if you reset the router.

### Using the new Python tool (please test)
You need Python, either 2 or 3.

See the project page: [Depau/fastgate-python](https://github.com/Depau/fastgate-python#installation)

### Using the old shell script
1. Get the script: [link](https://raw.githubusercontent.com/Nimayer/fastgate-toolkit/master/fastgate_tester.sh)
1. Edit it
1. Make it executable
1. `./fastgate_tester.sh getroot`

## Make them persistent
1. Remount filesystem read-write
    ```sh
    /statusapi/bin/mount -o remount,rw /
    ```
1. Push [`sshd.sh`](https://raw.githubusercontent.com/Nimayer/fastgate-toolkit/master/sshd.sh) to the gateway (i.e. with an HTTP server or a USB drive)
1.
    ```sh
    cp sshd.sh /etc/init.d/
    chmod 755 /etc/init.d/sshd.sh
    cd /etc/rc3.d/
    ln -s ../init.d/sshd.sh S99ssh
    ```
1. Remount filesystem read-only
    ```sh
    /statusapi/bin/mount -o remount,ro /
    ```
    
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