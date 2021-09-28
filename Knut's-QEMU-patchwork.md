My ongoing patch work with QEMU/KVM.

I maintain this to complement patch work done via the qemu-devel list.

See git://git.qemu.org/qemu.git for the official master project.

### SR/IOV emulation patches

I have implemented a set of patches to emulate SR/IOV in a virtual machine.
This patch set should be fully functional but lacks a fully implemented example device in QEMU.
Obviously I have tested and used it extensively on my device model which is on a format that does not fit 
well into QEMU (yet) and also others are known to have taken the patch set and made use of it. 

The latest version of this patch set is available in the [sriov_patches_v14](https://github.com/knuto/qemu/tree/sriov_patches_v14) branch.

In addition to the actual SR/IOV emulation support patches, I have written some example code to illustrate how to use the patches. 
This example code "emulates" an igb ethernet device based off the e1000e implementation in QEMU. 
This code is the final commit in [sriov_patches_v14](https://github.com/knuto/qemu/tree/sriov_patches_v14)

With v6 these patches are working to an extent where it demonstrates the patch set, but which does not really amount to a working device yet.

## Trying out the SR/IOV code using an igb device

On any recent Linux kernel, the igb driver will detect the emulated device and get as far as to enable interrupts, which does not work as the implementation is only partial.

I have been using a generic Qemu root port to test the device with, eg. start with something like

       qemu-kvm -M q35 \
          ...
          -device pcie-root-port,slot=2,id=pcie_port.2 \
          -device igb,bus=pcie_port.2

It is then possible to enable and disable VFs by either

1. loading/unloading the igb driver and use a nonzero value
       for the module parameter, eg

       rmmod igb
       modprobe igb max_vfs=2

2. or by using PCIe config space commands via /sys, eg.

       echo 7 > /sys/bus/pci/devices/0000\:03\:00.0/sriov_numvfs
       echo 0 > /sys/bus/pci/devices/0000\:03\:00.0/sriov_numvfs

It is still far from a working network device in any way,
but should hopefully be an improved starting point for a
complete implementation, and useful as a more up-to-date
device to demonstrate/play with SR/IOV on a VM.