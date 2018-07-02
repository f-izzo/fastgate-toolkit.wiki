- SoC Broadcom BCM963138
    - [ARM Cortex A9 dual core 1Ghz](https://www.broadcom.com/products/broadband/xdsl/bcm63138)
- 512MB DDR3-1600 RAM
- 512MB Flash

# WiFi hardware (wip)

- BCM43217 (14e4:a8db) - b/g/n 2x2
- BCM4366 (14e4:4365) - ac 4x4

```
# lscpu
Architecture:        armv7l
Byte Order:          Little Endian
CPU(s):              2
On-line CPU(s) list: 0,1
Thread(s) per core:  1
Core(s) per socket:  1
Socket(s):           2
Model:               1
CPU max MHz:         1000.0000
CPU min MHz:         200.0000
BogoMIPS:            1990.65
Flags:               swp half thumb fastmult edsp tls
```

```
# lshw
FASTGATE                       
    description: Computer
    width: 32 bits
    capabilities: smp
  *-core
       description: Motherboard
       physical id: 0
     *-memory
          description: System memory
          physical id: 0
          size: 435MiB
     *-cpu:0
          physical id: 1
          bus info: cpu@0
          size: 1GHz
          capacity: 1GHz
          capabilities: cpufreq
     *-cpu:1
          physical id: 2
          bus info: cpu@1
          size: 1GHz
          capacity: 1GHz
          capabilities: swp half thumb fastmult edsp tls cpufreq
     *-pci:0
          description: PCI bridge
          product: Broadcom Limited
          vendor: Broadcom Limited
          physical id: 100
          bus info: pci@0000:00:00.0
          version: b0
          width: 32 bits
          clock: 33MHz
          capabilities: pci pm pciexpress normal_decode bus_master cap_list
          configuration: driver=pcieport
          resources: irq:92 memory:90000000-90bfffff ioport:90c00000(size=1048576)
        *-network
             description: Network controller
             product: BCM43142 802.11b/g/n
             vendor: Broadcom Limited
             physical id: 0
             bus info: pci@0000:01:00.0
             version: 04
             width: 64 bits
             clock: 33MHz
             capabilities: pm msi pciexpress bus_master cap_list
             configuration: driver=pcieh latency=0
             resources: irq:92 memory:90800000-90807fff memory:90000000-907fffff memory:90c00000-90cfffff
     *-pci:1
          description: PCI bridge
          product: Broadcom Limited
          vendor: Broadcom Limited
          physical id: 101
          bus info: pci@0001:00:00.0
          version: b0
          width: 32 bits
          clock: 33MHz
          capabilities: pci pm pciexpress normal_decode bus_master cap_list
          configuration: driver=pcieport
          resources: irq:93 memory:a0000000-a00fffff
        *-network
             description: Ethernet interface
             product: Broadcom Limited
             vendor: Broadcom Limited
             physical id: 0
             bus info: pci@0001:01:00.0
             logical name: wl1
             version: 01
             serial: e8:d1:1b:41:64:7a
             width: 64 bits
             clock: 33MHz
             capabilities: pm msi pciexpress bus_master cap_list ethernet physical
             configuration: broadcast=yes driver=wl1 driverversion=7.14.164.307.cpe4.16L05.1-kdb latency=0 multicast=yes
             resources: irq:93 memory:a0000000-a0007fff
  *-scsi
       physical id: 1
       bus info: scsi@1
       logical name: scsi1
       capabilities: scsi-host
       configuration: driver=usb-storage
  *-network:0
       description: Ethernet interface
       physical id: 2
       logical name: eth3
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes multicast=yes
  *-network:1 DISABLED
       description: Ethernet interface
       physical id: 3
       logical name: ifb0
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes
  *-network:2
       description: Ethernet interface
       physical id: 4
       logical name: wl0.1
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes driver=wl driverversion=0 multicast=yes
  *-network:3
       description: Ethernet interface
       physical id: 5
       logical name: bcmsw
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes multicast=yes
  *-network:4
       description: Ethernet interface
       physical id: 6
       logical name: br0
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes driver=bridge driverversion=2.3 firmware=N/A ip=192.168.1.254 link=yes multicast=yes
  *-network:5
       description: Ethernet interface
       physical id: 7
       logical name: eth2
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes multicast=yes
  *-network:6 DISABLED
       description: Ethernet interface
       physical id: 8
       logical name: wl1.2
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes driver=wl1 driverversion=7.14.164.307.cpe4.16L05.1-kdb multicast=yes
  *-network:7
       description: Ethernet interface
       physical id: 9
       logical name: eth1
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes multicast=yes
  *-network:8
       description: Ethernet interface
       physical id: a
       logical name: wl0
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes driver=wl driverversion=0 multicast=yes
  *-network:9
       description: Ethernet interface
       physical id: b
       logical name: wl1.1
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes driver=wl1 driverversion=7.14.164.307.cpe4.16L05.1-kdb multicast=yes
  *-network:10
       description: Ethernet interface
       physical id: c
       logical name: eth0
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes ip=93.55.227.228 multicast=yes
  *-network:11 DISABLED
       description: interface
       physical id: d
       logical name: dsl0
       capabilities: physical
  *-network:12
       description: Ethernet interface
       physical id: e
       logical name: br2
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes driver=bridge driverversion=2.3 firmware=N/A link=no multicast=yes
  *-network:13
       description: Ethernet interface
       physical id: f
       logical name: eth4
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes multicast=yes
  *-network:14 DISABLED
       description: Ethernet interface
       physical id: 10
       logical name: ifb1
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes
  *-network:15
       description: Ethernet interface
       physical id: 11
       logical name: homespotgre
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes multicast=yes
  *-network:16 DISABLED
       description: Ethernet interface
       physical id: 12
       logical name: wl0.2
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes driver=wl driverversion=0 multicast=yes
  *-network:17
       description: Ethernet interface
       physical id: 13
       logical name: br1
       serial: [removed]
       capabilities: ethernet physical
       configuration: broadcast=yes driver=bridge driverversion=2.3 firmware=N/A link=yes multicast=yes
```