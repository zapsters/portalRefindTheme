# Portal Refind Theme

This is a custom portal refind theme made by me!

This comes with it's own themed icons, feel free to delete the icons folder and remove the corresponding `icon` line in `portalTheme.conf`

## Installing

#### For Linux:

1. Extract the complete `Portal Refind Theme.zip`
   at `~/boot/efi/EFI/refind` (or wherever your refind is located...),

   _I recommend making a_ `/portalTheme` _folder to keep organized in case you want to revert or change themes later!_

2. Back at our refind root, open `refind.conf`

3. Add `include portalTheme/portalTheme.conf`, at the bottom of the file.

4. Save and reboot! You should now have the portal theme.

## Some notes

There are multiple background images in the background folder, only one can be used with refind (I believe?). Edit portalTheme.conf to change the background image!

Also, I have a weird aspect ratio! My laptop is `3072 × 1920` with an aspect ratio of 16:10. The main `stamped_glados_awakes.png` is meant for a 16:10 screen, as refind will default to stretching this image to fit, not uniformly.

There are a bunch of themed images available in the `/backgrounds` folder, you should be able to customize your bootloader theme pretty easily through the `portalTheme.conf` file.

## Contributions

Want to edit something? Fork this and make a pull request!
