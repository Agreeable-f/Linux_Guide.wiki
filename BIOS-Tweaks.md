## BIOS Tweaks

These are the settings we need to change in the BIOS.

<div id='secure boot'/>

### [Disabling Secure Boot](https://github.com/Agreeable-f/Linux_Guide/wiki/Disabling-Secure-Boot)

Some Linux distros won't boot if "Secure Boot" is enabled, so we're going to disable it. Don't worry, you're not losing security by doing this.

To disable Secure Boot, navigate to the "Security" tab in your bios. (Some bios' may have it under advanced) Then, once you've found the "Secure Boot" option, highlight it by moving over it, then selecting it by hitting the "Enter" key on your keyboard, then selecting "Disabled", and hitting "Enter" once more.

<div id='usbboot'/>

### [Enabling USB Boot](https://github.com/Agreeable-f/Linux_Guide/wiki/Enabling-USB-Boot)

In ordered to boot of that USB drive we made in [Step 1.](https://github.com/Agreeable-f/Linux_Guide/wiki/Step-1.-Getting-Linux-on-your-USB) we need to enable "USB Boot"

Navigate to the "Boot" section and find "USB Boot". Like we did before, highlight it by moving over it, then selecting it by hitting the "Enter" key on your keyboard, then selecting "Enabled", and hitting "Enter" once more.

### [Changing the Boot Order](https://github.com/Agreeable-f/Linux_Guide/wiki/Changing-the-Boot-Order)

Lastly, we'll need to tell your computer what drive too boot off of. In our case, it's the USB drive. (Optionally, you can try using the [Boot Menu]() instead. Make sure to hit F10 to save and exit)

To do this, navigate to the "Boot" section of your bios. (if your bios has a "Item Specific Help" section on the right then follow the instructions to move your USB drive, probably called "USB HDD: Generic USB Device", to the top of the list)

Once that is all done, hit the "F10" key on your keyboard to Save and Exit. (Optionally you could go to the exit tab and select "Exit Saving Changes") This should reboot your computer into the USB drive you just set.

You should now be able to move on to [Step 3.](https://github.com/Agreeable-f/Linux_Guide/wiki/Step-3.-Learning-Linux)
