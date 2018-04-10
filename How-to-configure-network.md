I assume you already extracted latest pulseaudio nuc server on usb flash and want to customize network settings when nuc boots.

Let take a look at the usb contents one more time:

```
# ls -1 --group-directories-first /mnt/usbstick
    EFI
    00-pulseaudio_custom_rootfs.tar.bz2
    pulseaudio.iso
```
Main nuc image kept in the pulseaudio.iso and its readonly.\
However user can provide additional archives with files which will be applied on top of the main image.\
For example there maybe several files formatted as `*-pulseaudio_custom_rootfs.tar.bz2` on local usb:
```
  # ls -1 --group-directories-first /mnt/usbstick/*custom_rootfs.tar.bz2
    00-pulseaudio_custom_rootfs.tar.bz2
    01-network-pulseaudio_custom_rootfs.tar.bz2
    02-rootpassword-pulseaudio_custom_rootfs.tar.bz2
```
These files will be applied on boot during initrd stage in their natural order(00 first, then 01 and so on) and override contents of the main image.

Check out included `00-pulseaudio_custom_rootfs.tar.bz2` for reference. Its just an archive where each file has exactly absolute path it suppose to override on nuc.

Let create custom archive with wifi connection using password.
pulseaudio nuc server is using NetworkManager.Thus configuration files could be just copied from any existing linux with using networkmanager.\
Below I'm going to create everything manually to explain process better:

1. Create directory ~/wifi
   ```
   mkdir -p ~/wifi/etc/NetworkManager/system-connections
   touch ~/wifi/etc/NetworkManager/system-connections/wifi
   ```
2. Edit `~/wifi/etc/NetworkManager/system-connections/wifi` with lines:
   ```
    [connection]
    id=Gl_5g
    uuid=eb1b27c8-7ad2-4495-9a4e-305360919dab
    type=wifi
    autoconnect-priority=10
    permissions=

    [wifi]
    mac-address-blacklist=
    mode=infrastructure
    ssid=WifiSSID

    [wifi-security]
    key-mgmt=wpa-psk
    psk=12345678

    [ipv4]
    dns-search=
    method=auto

    [ipv6]
    addr-gen-mode=stable-privacy
    dns-search=
    method=ignore
   ``` 
3. Replace `ssid=WifiSSID` and `psk=12345678` with your actual access point name and password
4. Create archive with command `tar cjf ~/01-network-pulseaudio_custom_rootfs.tar.bz2 -C ~/wifi/ .`
5. Put archive in the root of usb stick. That's it! Now wifi will be connected automatically when nuc boots




