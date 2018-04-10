Pulseaudio nuc server shipped as an single archive.\
1. First of all download latest pulseaudio_nucserver archive from [Releases page](https://github.com/danilovsergei/pulseaudio_nuc_server/releases)\
I assume you saved it as ~/Downloads/pulseaudio_nucserver_2018-04-05T01_14.tar.xz
2. Prepare your usb flash to make it bootable.
  * Run `dmesg` command in terminal to find out usb device name.
  * In dmesg output Find out latest record mentions `Attached SCSI removable disk`\
    Mine looks like `[sdc] Attached SCSI removable disk`. Which means sdc is my usb device name.
  * Write it down and make sure to correctly type it. Its very important.
  * We are going to wipe everything from /dev/sdc and create new FAT32 EFI partition:\
    **WARNING** Make sure to use correct device name. With wrong name you can wipe your main disk!!

    **`wipefs -a /dev/sdc`**  to wipe all existing partitions from usb\
    **`sgdisk --new=1:0:0 --typecode=1:ef00 /dev/sdc`**     to create new bootable EFI partition\
    **`mkfs.vfat -F32 -n PULSE /dev/sdc1`**     to format partition to FAT32
  * Mount flash and extract pulseaudio archive on it. I assume you mounted it to /mnt/usbstick:
    ```
    tar xfv ~/Downloads/pulseaudio_nucserver_2018-04-05T01_14.tar.xz -C /mnt/usbstick
    ```
    Usb content should like like:
    ```
    # ls -1 --group-directories-first /mnt/usbstick
       EFI
       00-pulseaudio_custom_rootfs.tar.bz2
       pulseaudio.iso
    ```
  * That's it! It should be enough to boot this usb using default settings.\
    However you probably also would want to make nuc automatically connect to your network.\
    While default settings only allow to connect it via ethernet using dhcp.\
    Checkout [How to configure network](https://github.com/danilovsergei/pulseaudio_nuc_server/wiki/How-to-configure-network) to setup automatic connection to password protected wifi access points or static ethernet 
    
    


