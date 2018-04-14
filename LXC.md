### Notes: 
LXC is currently __not working__ because of missing `libcap`

### Intro
A `ls` in `/bin` reveals interesting stuff: LXC.
This page can be used as a scratchpad until enough information to do something meaningful is gathered.

A custom `PATH` might be useful:

```sh
export PATH="/statusapi/usr/bin:/statusapi/usr/sbin:/statusapi/bin:/statusapi/sbin:/usr/bin:/bin"
```

The FastGATE firmware includes LXC 1.0.6 binaries

## Creating an LXC container

__Note:__ To reach the internet in case the FastGATE __is not__ your gateway
- add the default route to your other router
```
ip route add default via 192.168.1.1 dev br0
```
- then add a dns server to /etc/resolv.conf
```
nameserver 1.1.1.1
nameserver 1.0.0.1
#nameserver ::1
#nameserver 127.0.0.1
domain Home
```

### Creating a container on the fastgate
```
lxc-create -P /mnt/sda1 -t download -n lxc-test -- --no-validate
```
Will fail because the `tar` built in busybox is missing the `-J` option

### Creating a container on another computer
You can create a compatible container: 
- by using the `lxc1`(v1.x) package on ubuntu or debian
- by using a more recent version of LXC (v2.x,v3.x)

In both cases you have to customize the container configuration to fit the FastGATE,
the configuration created by v1.x is more compatible, but you can replace it with a working one.

How to do it:
```
lxc-create -P ~/lxc -t download -n lxc-test
```
> The `-P` flag is needed to set a custom container folder

After creating the container you need to copy the folder named as your container (e.g. lxc-test) inside the fastgate, preferably inside a USB flash drive to have persistence and avoid __nand flash wear__

## Customizing the container configuration
A working minimal container configuration is the following
```
# Distribution configuration
lxc.include = /share/lxc/config/debian.common.conf

# Container specific configuration
lxc.rootfs = /mnt/sda1/lxc-test/rootfs
#lxc.rootfs.backend = dir
lxc.utsname = lxc-test

# Network configuration
lxc.network.type = veth
lxc.network.link = br0
# LXC can't create automatically the default bridge lxcbr0
lxc.network.flags = up
lxc.network.hwaddr = 00:16:3e:b0:5d:01
```

## Starting a container
You can start the container with the command
```
lxc-start -P /mnt/sda1 -n lxc-test
```

It will probably fail with the message
```
# lxc-start -P /mnt/sda1 -n lxc-test
ERR: bdmf_attrelem_add_as_buf#4215: ucast: status:No resources. attribute:ipv6_host_address_table  index:0
lxc-start: /dev/.lxc is not setup - taking fallback
lxc-start: unknown capability sys_module
lxc-start: failed to drop capabilities
lxc-start: failed to setup the container
lxc-start: invalid sequence number 1. expected 2
lxc-start: failed to spawn 'lxc-test'
lxc-start: The container failed to start.
lxc-start: Additional information can be obtained by setting the --logfile and --logpriority options.
```

This can be due to libcap missing in the firmware.
Disabling the config line
```
# Default capabilities
lxc.cap.drop = sys_module mac_admin mac_override sys_time
```
Does not work because it gives problems when starting the container.
