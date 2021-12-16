We tried to port our WasmEdge on the seL4 RTOS to Raspberry Pi hardware with the following steps:

- There is a tutorial about [Running seL4 on the Raspberry Pi 3B/3B+](https://docs.sel4.systems/Hardware/Rpi3.html) at the [seL4 Official Support Platform][].
- We followed steps at [Running seL4 on the Raspberry Pi 3B/3B+](https://docs.sel4.systems/Hardware/Rpi3.html) to run [sel4test](https://github.com/seL4/sel4test):
  - Build [u-boot](https://github.com/u-boot/u-boot.git) with reverted commit [995eab8b](https://github.com/u-boot/u-boot/commit/995eab8b5b580b67394312b1621c60a71042cd18).
  - Successfully load sel4test image by compiled u-boot.
  - By default, sel4test shows output logs through UART0.
  > You need to connect a serial cable to UART0 on your Raspberry Pi 3, because this is the line on which seL4 dumps its boot log and the line on which seL4-test also dumps the output from all of its tests. The settings should be 115200 baud, 8-N-1 signal bits.
  - After connecting UART0 with FTDI Basic Breakout. We successfully ran sel4test on Raspberry Pi 3B+.

After successfully running sel4test on Raspberry Pi 3B+, we started trying to port our [wasmedge-sel4][] on Raspberry Pi 3B+ and found:

- Our [wasmedge-sel4][] is based on [camkes-vm-examples][], but [camkes-vm-examples][] shows no Raspberry Pi support by default.
- [seL4 Official Support Platform][] only shows we could run seL4 kernel on Raspberry Pi 3B. However, [camkes-vm-examples][] runs additional guest Linux on seL4 kernel, and [camkes-vm-examples][] only support the following hardware by default: Exynos5, TK1, TX1, TX2.
- So we need to port [camkes-vm-examples][] to Raspberry Pi 3B on our own.
- According to [How do I update camkes-vm-apps to support platform 'X'](https://github.com/seL4/camkes-vm-examples#how-do-i-update-camkes-vm-apps-to-support-platform-x):
  - The target hardware needs to support GICv2. Unfortunately, Raspberry Pi 3 is not supported GICv2.
  > Does your platform use a GICv2 or GICv3? Note: We currently only support a virtual GICV2, with virtual GICV3 support under-development.
  - We found that Raspberry Pi 4 has GICv2, but [seL4 Offical Support Platform][] shows no support for Raspberry Pi 4. We need to do it on our own.

When porting our [wasmedge-sel4][] to Raspberry Pi 4, we found [tiiuae/camkes-vm-examples](https://github.com/tiiuae/camkes-vm-examples/tree/rpi4/). They forked [camkes-vm-examples][] to support Raspberry Pi 4.

With [tiiuae/camkes-vm-examples](https://github.com/tiiuae/camkes-vm-examples/tree/rpi4/), we've successfully built and ran `camkes-vm-examples` on Raspberry Pi 4 by the following steps:

- Recompile `u-boot.bin` with 64-bit.
- Add `arm_64bit=1` to `config.txt`
- Add Raspberry Pi 4 related files:
  - `start4.elf`
  - `bcm2711-rpi-400.dtb`

There are outputs when running `vm_cross_connector` example on Raspberry Pi 4:

```
U-Boot 2021.10-00815-gf200a4bcec-dirty (Nov 01 2021 - 18:45:21 +0800)

DRAM:  7.1 GiB
RPI 4 Model B (0xd03114)
MMC:   mmcnr@7e300000: 1, emmc2@7e340000: 0
Loading Environment from FAT... Unable to read "uboot.env" from mmc0:1... In:    serial
Out:   serial
Err:   serial
Net:   eth0: ethernet@7d580000
PCIe BRCM: link up, 5.0 Gbps x1 (SSC)
starting USB...
Bus xhci_pci: Register 5000420 NbrPorts 5
Starting the controller
USB XHCI 1.00
scanning bus xhci_pci for devices... 2 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot:  0
U-Boot>
U-Boot> fatload mmc 0 0x1000000 capdl-loader-image-arm-bcm2711
33831104 bytes read in 1434 ms (22.5 MiB/s)
U-Boot> bootelf 0x1000000
## Starting application at 0x03619000 ...

ELF-loader started on CPU: ARM Ltd. Cortex-A72 r0p3
  paddr=[3619000..56390ff]
No DTB passed in from boot loader.
Looking for DTB in CPIO archive...found at 386d2b8.
Loaded DTB from 386d2b8.
   paddr=[126f000..1275fff]
ELF-loading image 'kernel' to 1000000
  paddr=[1000000..126efff]
  vaddr=[8001000000..800126efff]
  virt_entry=8001000000
ELF-loading image 'capdl-loader' to 1276000
  paddr=[1276000..321efff]
  vaddr=[400000..23a8fff]
  virt_entry=409030
Enabling hypervisor MMU and paging
Jumping to kernel-image entry point...

Bootstrapping kernel
available phys memory regions: 3
  [1000000..3c000000]
  [40000000..fc000000]
  [100000000..200000000]
reserved virt address space regions: 3
  [8001000000..800126f000]
  [800126f000..8001276000]
  [8001276000..800321f000]
Booting all finished, dropped to user space
run@main.c:1156 Invalid 'num_vcpus' attribute setting: Exceeds maximum number of supported nodes. Capping value to CONFIG_MAX_NUM_NODES (1)
_utspace_split_alloc@split.c:266 Failed to find any untyped capable of creating an object at address 0xff846000
Loading Linux: 'linux' dtb: ''
install_linux_devices@main.c:651 module name: map_frame_hack
install_linux_devices@main.c:651 module name: init_ram
install_linux_devices@main.c:651 module name: virtio_con
install_linux_devices@main.c:651 module name: cross_vm_connections
libsel4muslcsys: Error attempting syscall 215
libsel4muslcsys: Error attempting syscall 215
vm_ram_touch@guest_ram.c:157 Failed to touch ram region: Not registered RAM region
[    0.563803] cacheinfo: Unable to detect cache hierarchy for CPU 0
[    0.578091] brd: module loaded
[    0.587992] loop: module loaded
[    0.592531] Loading iSCSI transport class v2.0-870.
[    0.599772] libphy: Fixed MDIO Bus: probed
[    0.605678] bcmgenet fd580000.ethernet: GENET 5.0 EPHY: 0x0000
[    0.613017] bcmgenet fd580000.ethernet: using random Ethernet MAC
[    0.632143] libphy: bcmgenet MII bus: probed
[    0.684194] unimac-mdio unimac-mdio.-19: Broadcom UniMAC MDIO bus
[    0.692568] usbcore: registered new interface driver uas
[    0.699204] usbcore: registered new interface driver usb-storage
[    0.706797] mousedev: PS/2 mouse device common for all mice
[    0.713895] sdhci: Secure Digital Host Controller Interface driver
[    0.721570] sdhci: Copyright(c) Pierre Ossman
[    0.727178] sdhci-pltfm: SDHCI platform and OF driver helper
[    0.734395] ledtrig-cpu: registered to indicate activity on CPUs
[    0.741935] hid: raw HID events driver (C) Jiri Kosina
[    0.748430] usbcore: registered new interface driver usbhid
[    0.755257] usbhid: USB HID core driver
[    0.760318] Initializing XFRM netlink socket
[    0.766100] NET: Registered PF_INET6 protocol family
[    0.773016] Segment Routing with IPv6
[    0.777754] NET: Registered PF_PACKET protocol family
[    0.784144] bridge: filtering via arp/ip/ip6tables is no longer available by default. Update your scripts to load br_netfilter if you need this.
[    0.799732] Key type dns_resolver registered
[    0.805625] Loading compiled-in X.509 certificates
[    0.811799] Key type ._fscrypt registered
[    0.816827] Key type .fscrypt registered
[    0.821725] Key type fscrypt-provisioning registered
[    0.828559] initcall clk_disable_unused blacklisted
[    0.839079] Freeing unused kernel memory: 3968K
[    0.845087] Run /init as init process
[    0.849725]   with arguments:
[    0.853652]     /init
[    0.856615]   with environment:
[    0.860717]     HOME=/
[    0.863712]     TERM=linux
[    0.867114]     initcall_blacklist=clk_disable_unused
Starting syslogd: OK
Starting klogd: OK
Running sysctl: OK
Initializing random number generator... [    0.952437] random: dd: uninitialized urandom read (512 bytes read)
done.
Starting network: OK
[    0.984535] connection: disagrees about version of symbol module_layout
[    0.994040] connection: disagrees about version of symbol module_layout
insmod: can't insert '/lib/modules/5.12.0-rc6+/kernel/drivers/vmm/connection.ko': invalid module format

Welcome to Buildroot
buildroot login: root
```

We also patched our [wasmedge-sel4][] at branch [dm4/rpi4](https://github.com/second-state/wasmedge-seL4/tree/dm4/rpi4), and successfully built wasmedge for Raspberry Pi 4.

However, we couldn't make our [wasmedge-sel4][] image boot on Raspberry Pi 4. There are outputs when we try to boot:

```
U-Boot 2021.10-00815-gf200a4bcec-dirty (Nov 01 2021 - 18:45:21 +0800)

DRAM:  7.1 GiB
RPI 4 Model B (0xd03114)
MMC:   mmcnr@7e300000: 1, emmc2@7e340000: 0
Loading Environment from FAT... Unable to read "uboot.env" from mmc0:1... In:    serial
Out:   serial
Err:   serial
Net:   eth0: ethernet@7d580000
PCIe BRCM: link up, 5.0 Gbps x1 (SSC)
starting USB...
Bus xhci_pci: Register 5000420 NbrPorts 5
Starting the controller
USB XHCI 1.00
scanning bus xhci_pci for devices... 2 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot:  0
U-Boot>
U-Boot> fatload mmc 0 0x80000000 capdl-loader-image-arm-bcm2711-wasmedge
190469608 bytes read in 7931 ms (22.9 MiB/s)
U-Boot> bootelf 0x80000000
## Starting application at 0x0cb84000 ...

ELF-loader started on CPU: ARM Ltd. Cortex-A72 r0p3
  paddr=[cb84000..1810c0ff]
No DTB passed in from boot loader.
Looking for DTB in CPIO archive...found at cdd7808.
Loaded DTB from cdd7808.
   paddr=[126f000..1275fff]
ELF-loading image 'kernel' to 1000000
  paddr=[1000000..126efff]
  vaddr=[8001000000..800126efff]
  virt_entry=8001000000
ELF-loading image 'capdl-loader' to 1276000
  paddr=[1276000..c78efff]
  vaddr=[400000..b918fff]
  virt_entry=409030
"Sync
```

The booting process hangs at error log `"Sync`. We think it's trying to print some error logs like `"Synchronous Abort" handler`. We tried to load our image to a different memory address and rebuilt the image with `-Os` compiler option to make our image smaller, but still couldn't solve this booting problem now.

[seL4 Official Support Platform]: https://docs.sel4.systems/Hardware/
[wasmedge-sel4]: https://github.com/second-state/wasmedge-seL4
[camkes-vm-examples]: https://github.com/seL4/camkes-vm-examples
