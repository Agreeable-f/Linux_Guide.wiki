<div id='step2'/>

# Step 2. Booting into Linux

Booting into Linux is the final hurdle before you can start learning about it, and using it.

#### NOTE: Not every bios is the same, so while this section provides guidence, it may not be exactly the same as your system.

<div id='bios'/>

## The BIOS

The BIOS is like integrated software on the motherboard that lets you change some special settings about your computer.

The BIOS is also where you can change what drive your pc uses to boot. We'll be going into it to tell your pc to boot off your USB drive with Linux on it.

<div id='tobios'/>

### [Getting to your BIOS](https://github.com/Agreeable-f/Linux_Guide/wiki/Getting-to-your-BIOS)

To get to your BIOS you will need to hold a key while your computer is booting.

Some computers will tell you what key leads to the bios when they boot. Most commonly it will be the "delete" or del key on more modern systems. Other common keys would be f2, f8, f11, f10, or f1. You can hold them all at once if you're really not sure but that's not reccomended.

 (On some laptops and keyboards these may be on your number keys and you might have to hold fn as well)

<div id='navbios'/>

### [Navigating your BIOS](https://github.com/Agreeable-f/Linux_Guide/wiki/Navigating-your-BIOS)

Navigation or more simply moving around in your BIOS is done mostly through arrow keys and the enter key, though some allow you to use your mouse. Once you're done making changes, the f10 key will be to save and exit. (Optionally you could go to the exit tab and select "Exit Saving Changes")

If your bios has an advanced mode, you'll want to enable it.

<div id='secure boot'/>

### [Disabling Secure Boot](https://github.com/Agreeable-f/Linux_Guide/wiki/Disabling-Secure-Boot)

Some Linux distros won't boot if "Secure Boot" is enabled, so we're going to disable it. Don't worry, you're not losing security by doing this.

To disable Secure Boot, navigate to the "Security" tab in your bios. (Some bios' may have it under advanced) Then, once you've found the "Secure Boot" option, highlight it by moving over it, then selecting it by hitting the "Enter" key on your keyboard, then selecting "Disabled", and hitting "Enter" once more.

<div id='usbboot'/>

### [Enabling USB Boot](https://github.com/Agreeable-f/Linux_Guide/wiki/Enabling-USB-Boot)

In ordered to boot of that USB drive we made in [Step 1.](https://github.com/Agreeable-f/Linux_Guide/wiki/Step-1.-Getting-Linux-on-your-USB) we need to enable "USB Boot"

Navigate to the "Boot" section and find "USB Boot". Like we did before, highlight it by moving over it, then selecting it by hitting the "Enter" key on your keyboard, then selecting "Enabled", and hitting "Enter" once more.

<div id='bootorder'/>

### [Changing the Boot Order](https://github.com/Agreeable-f/Linux_Guide/wiki/Changing-the-Boot-Order)

Lastly, we'll need to tell your computer what drive too boot off of. In our case, it's the USB drive. (Optionally, you can try using the [Boot Menu]() insteadMake sure to hit F10 to save and exit)

To do this, navigate to the "Boot" section of your bios. (if your bios has a "Item Specific Help" section on the right then follow the instructions to move your USB drive, probably called "USB HDD: Generic USB Device", to the top of the list)

Once that is all done, hit the "F10" key on your keyboard to Save and Exit. (Optionally you could go to the exit tab and select "Exit Saving Changes") This should reboot your computer into the USB drive you just set.

You should now be able to move on to [Step 3.](https://github.com/Agreeable-f/Linux_Guide/wiki/Step-3.-Learning-Linux)

<div id='navventoy'/>
<details>
<summary> Optional step: Navigating Ventoy</summary>

#### NOTE: If you used [Rufus](https://github.com/Agreeable-f/Linux_Guide/wiki/Option-2.-Rufus) or [Balena Etcher](https://github.com/Agreeable-f/Linux_Guide/wiki/Step-1.-Getting-Linux-on-your-USB#o1etcher) you can skip to [The Live Environment](#liveenv)

Navigating Ventoy is pretty simple and not too different from how most Linux distros boot when installed.

</details>

<div id='bootmenu'/>
<details>
<summary> Alternative step: Using the Boot menu </summary>
<br>
Most computers have a key that you can hold to simply select a boot drive instead of having to change the boot order in the bios. Most commonly this key is F12.

</details>
