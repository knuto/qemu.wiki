My ongoing patch work with QEMU/KVM.

I maintain this to complement patch work done via the qemu-devel list.

See git://git.qemu.org/qemu.git for the official master project.

### SR/IOV emulation patches

I have implemented a set of patches to emulate SR/IOV in a virtual machine.
This patch set should be fully functional but lacks a fully implemented example device in QEMU.
Obviously I have tested and used it extensively on my device model which is on a format that does not fit 
well into QEMU (yet) and also others are known to have taken the patch set and made use of it. 

The latest version of this patch set is available in the [sriov_patches_v7](https://github.com/knuto/qemu/tree/sriov_patches_v7) branch.

In addition to the actual SR/IOV emulation support patches, I initially wrote some example code to illustrate how to use the patches. This example code "emulates" an igb ethernet device by a very rude subclassing of functionality from the e1000, which igb seems to be based on. This code is present in the [sriov_patches_v6](https://github.com/knuto/qemu/tree/sriov_patches_v6) with an earlier base which I haven't had time to rebase yet.

With v6 these patches are working to an extent where it demonstrates the patch set, but which does not really amount to a working device yet.