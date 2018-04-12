# Setting up a chroot on a FastGATE gateway

## Preparing a USB drive
You will need an ext-formatted USB drive to store it. Current firmwares run Linux 3.4.11 which doesn't support some filesystem features recent kernels found on most GNU/Linux distros do, and will refuse to mount it unless new features are disabled at creation time.

An easy way to get going is using the gateway to format it.

1. Using a computer, make sure the USB drive has a MBR partition table and a sufficiently big partition.
1. Connect the USB drive to the gateway and SSH into it.
1. Create an ext2 filesystem on the partition (it will likely take a while):
    ```sh
    /statusapi/sbin/mkfs.ext2 /dev/sda1
    ```
1. Either mount it or reboot the router so it's automatically mounted on `/mnt/sda1`:
    ```sh
    mount /dev/sda1 /mnt/sda1
    ```

## Creating a Debian chroot
If you don't like Debian, you can create a chroot with another distro, i.e. [Arch Linux ARM](https://archlinuxarm.org/platforms/armv7). Make sure binaries are built for CPUs without hard float support.

Pre-made Debian sid armel chroot (Apr 10 2018): [link](https://drive.google.com/open?id=17MM_UKKsVRZEEtRUKZs7WC45cyVw7cJ6)

Guide from Debian wiki: [link](https://wiki.debian.org/ArmHardFloatChroot) (replace `armhf` with `armel`)

1. Install dependencies:
    ```sh
    apt install debootstrap qemu-user-static
    ```
1. Create chroot:
    ```sh
    qemu-debootstrap --arch=armel sid sid-armel http://ftp.debian.org/debian/
    ```
1. Compressing the chroot:
    ```sh
    tar -caJf sid-armel.tar.xz sid-armel
    ```

1. Transfer the chroot to the gateway. One easy way is using Python's built-in HTTP server.
    1. On your computer:
        ```sh
        python3 -m http.server` (`-p ####` if you want to use a different port)
        ```
    1. On the gateway:
        ```sh
        cd /mnt/sda1
        wget http://<computer ip address>:8000/sid-armel.tar.xz
        ```
1. Decompress the chroot:
    ```sh
    /statusapi/bin/tar -xJf sid-armel.tar.xz
    ```
1. Chroot
    1. Download the chroot script on your computer: [link](http://github.com/Nimayer/fastgate-toolkit/raw/master/chroot.sh)
    1. Edit the script if you used different paths.
    1. Use Python's HTTP server to transfer it to the gateway — included busybox doesn't have HTTPS support and will not download files from GitHub.
    1. `./chroot.sh`