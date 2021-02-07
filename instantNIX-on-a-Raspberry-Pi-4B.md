https://hydra.nixos.org/build/134720986/download/1/nixos-sd-image-21.03pre262561.581232454fd-aarch64-linux.img.zst

**Note:** *The Pi 4B, as of writing, is not yet officially supported by NixOS. This means this guide might be outdated by the time you read this and you should use the official image. It also means that some of the contents of `raspi4.nix` could be outdated and wrong.*

1. Download the latest Raspberry Pi 4 B image
   Make sure it is from a successful build, [Hydra builds](https://hydra.nixos.org/build/134720986) fail from time to time
   ```
   curl https://hydra.nixos.org/build/134720986/download/1/nixos-sd-image-21.03pre262561.581232454fd-aarch64-linux.img.zst | unzstd - > nixos-sd-image-21.03pre262561.581232454fd-aarch64-linux.img
2. Compare the hash with that from the hydra build site, to make sure the image integrity was preserved.
   sha256 nixos-sd-image-21.03pre262561.581232454fd-aarch64-linux.img
   ```
   # should output: 2f756bc08a5f1e286a82ea4c9a50892f2aa9fd1688be37a85d4e36776569763e in case of this image
   ```
3. Write the image to an SD-card:
   ```
   lsblk  # lists the devices connected to your PC, memory cards should start with "mmcblk"
   sudo dd bs=65536 conv=noerror,sync status=pgrogress if=nixos-sd-image-21.03pre262561.581232454fd-aarch64-linux.img of=/dev/mmcblkX
   ```
   **Double-check the output file part (`of=/dev/...`) or you will potentially overwrite entire disks, that might have data you still need.**
   You don't need to resize or partition anything, the image takes care of that.
4. Insert the card into the Raspberry Pi, connect a screen and keyboard and power on.
   You should boot into NixOS
5. Copy the [config file](https://github.com/instantOS/instantNIX/blob/dev/utils/raspi4.nix) to `/etc/nixos/configuration.nix` and inspect `/etc/nixos/hardware-configuration.nix` for a `fileSystems = { "/" ...` part, that might need to be deleted.
6. Switch to the new configuration with `sudo nixos-rebuild switch`

![instantwm raspberry pi](https://user-images.githubusercontent.com/11145016/107147811-53d99280-6950-11eb-8663-1dcbe5d14a53.png)

![wallpaper raspberry pi](https://user-images.githubusercontent.com/11145016/107147813-589e4680-6950-11eb-9d65-534197135768.png)