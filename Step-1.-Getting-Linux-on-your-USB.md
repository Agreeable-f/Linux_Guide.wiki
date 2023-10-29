### For putting Linux on the USB we have a few options. Doing any one of which will remove everything on your USB drive so make sure you have everything backed up.

(Each section has their own dedicated page which you can access by either using the side bar or clicking the header of that section, or you can follow their respective guides here.)

<div id='o1balena'/>

## [Option 1. Balena Etcher (We'll be using this option for the rest of the guide)](https://github.com/Agreeable-f/Linux_Guide/wiki/Option-1.-Balena-Etcher)

<details>
<summary> Option 1. Balena Etcher</summary>
<br>
Balena Etcher etches or burns the image on to that USB. Similar to burning a CD back in the day. This means that you will only be able to boot to that single ISO or image that's burned to that USB drive. Though much more limited this method is alot simpler and will serve it's purpose for this guide.

#### NOTE: You can use your USB drive for other things after this. You'll just have to format your drive.

<div id='dlbalena'/>

### Downloading Balena Etcher

Doanload link: https://etcher.balena.io/#download-etcher

For Balena Etcher we'll use the portable version as it skips the need to install.

![Balena Etcher download button](https://github.com/Agreeable-f/Linux_Guide/blob/main/Images/balena_download.png)

Now plug in your USB drive and you're ready to use etcher.

<div id='useetcher'/>

### Using Etcher

To open Etcher, simply run the .exe you just downloaded (probably in your downloads). (If you don't see the .exe at the end don't worry. Go to the view tab at the top of file explorer, and click the "Show file extensions" check box. You should now be able to see the .exe)

To run the .exe you can either double click it (left click). Or right click it and select run as admin.(NOTE: Running as admin may fix some issues when running Etcher so it is generally suggested to use this method) This should open Etcher.

Now that Etcher is open you should see an big button on the left saying "Flash from file". Click that button and select the Fedora Linux ISO that you downloaded in [Prep. Shopping List](#shopping_list). (probably in your downloads)

![Balena Etcher Flash Button](https://github.com/Agreeable-f/Linux_Guide/blob/main/Images/balena_image_button.png)

Once you have your ISO selected make sure you have your USB drive selected. To do this, click the "select drive" button and pick your USB drive.

![Balena Etcher Select Target Button](https://github.com/Agreeable-f/Linux_Guide/blob/main/Images/balena_Select_target_button.png)

Make sure everything is correct and if it is, click the big flash button and let it do it's thing.

![Balena Etcher Flash Button](https://github.com/Agreeable-f/Linux_Guide/blob/main/Images/balena_flash_button.png)

Let it finish and when it does, you're ready to use your USB. No need to un-plug it as we'll be using it in [Step 2.](https://github.com/Agreeable-f/Linux_Guide/wiki/Step-2.-Booting-into-Linux)
</details>

<div id='o2rufus'/>

## [Option 2. Rufus](https://github.com/Agreeable-f/Linux_Guide/wiki/Option-2.-Rufus)

<details>
<summary> Option 2. Rufus </summary>
<br>
Rufus creates a bootable install of linux (or whatever OS you chose). However, you will only be able to boot to that single ISO or image that's burned to that USB drive.

<div id='dlrufus'/>

### Downloading Rufus

Download Link: https://rufus.ie/

Scroll down a bit until you see the download section. You'll want the one with p.exe at the end. This signifies it's the portable version. We'll be using the portable version as it skips the need to install.

![Rufus download button](https://github.com/Agreeable-f/Linux_Guide/blob/main/Images/rufus_download.png)

Now plug in your USB drive and you're ready to use Rufus.

<div id='userufus'/>

### Using Rufus

To open Rufus, simply run the .exe you just downloaded (probably in your downloads). (If you don't see the .exe at the end don't worry. Go to the view tab at the top of file explorer, and click the "Show file extensions" check box. You should now be able to see the .exe)

To run the .exe you can either double click it (left click). Or right click it and select run as admin.(NOTE: Running as admin may fix some issues when running Rufus so it is generally suggested to use this method) When it asks you if you want to check for updates click no. This should open Rufus.

Now that Rufus is open it should automatically detect your USB drive. If not, click the little down arrow on the right under "Devices" and choose the correct one.

![Rufus Device Arrow](https://github.com/Agreeable-f/Linux_Guide/blob/main/Images/rufus_drive_button.png)

Now that your USB drive is selected you can chose the ISO that rufus will install. To do this, simply click the "SELECT" button, then find your ISO (probably in your downloads).

![Rufus Select Button](https://github.com/Agreeable-f/Linux_Guide/blob/main/Images/rufus_select_button.png)

Once your ISO has been selected you can click the "START" button at the bottom for it to start writing your Linux ISO to your USB drive.

#### NOTE: If you want to actually install linux to this USB drive you can move the "Persistent partition size" slider all the way to the right. This will allow that space to be installed to, however this guide doesn't cover that.

![Rufus Start Button](https://github.com/Agreeable-f/Linux_Guide/blob/main/Images/rufus_start_button.png)

Let it finish doing it's thing and when it's done you can close Rufus. No need to un-plug your USB drive as we'll be using it in [Step 2.](https://github.com/Agreeable-f/Linux_Guide/wiki/Step-2.-Booting-into-Linux)
</details>

<div id='o3ventoy'/>

## [Option 3. Ventoy](https://github.com/Agreeable-f/Linux_Guide/wiki/Option-3.-Ventoy)

<details>
<summary> Option 3. Ventoy </summary>
<br>

#### NOTE: Ventoy creates a [bootloader](#Term_Bootloader) on your USB drive that will allow you to select whatever ISO you want (as long as it's on the USB drive). It also allows you to quickly chose between whatever distro's ISO you have on your ventoy

<div id='dlventoy'/>

### Downloading Ventoy

Download link: https://github.com/ventoy/Ventoy/releases

You'll want the one with windows.zip at the end. As ventoy gets updated the verison number will change. As of making this guide it's 1.0.94.

![Ventoy Download Button](https://github.com/Agreeable-f/Linux_Guide/blob/main/Images/ventoy_download.png)

Once you have Ventoy downloaded, You're ready to set it up for use

<div id='suventoy'/>

### Setting up Ventoy

There's a more informative guide on how to do this here: https://www.ventoy.net/en/doc_start.html

#### NOTE: The above guide doesn't cover things super in-depth so if you're a total novice it may be intimidating.


First, unzip the .zip that you downloaded. To do this open file explorer and find the .zip file you just downloaded (probably in your downloads). Right click on the file and click extract here. 

![Extract here Menu]()

This will make a folder named the same as the zip file. (If you don't see the .zip at the end don't worry. Go to the view tab at the top of file explorer, and click the "Show file extensions" check box. You should now be able to see the .zip)

(Optionally, If you want to be organized i suggest putting the ventoy folder in your documents folder for easy access. Now it won't get lost in your downloads.) 

Now, plug in your USB drive and you're ready to use ventoy.

<div id='useventoy'/>

### Using Ventoy

#### NOTE: If you've already installed ventoy on your USB you can skip to [Putting Your ISO on your USB](#isotoventoy).

First, run the file named "Ventoy2Disk.exe". This will be in that folder you just extracted. (If you don't see the .exe at the end don't worry. Go to the view tab at the top of file explorer, and click the "Show file extensions" check box. You should now be able to see the .exe)

You can either double click it(left click). Or right click it and select run as admin.(NOTE: Running as admin may fix some issues when running ventoy so it is generally suggested to use this method) This should open the ventoy tool.

Now that you have ventoy open we're ready to install it to your USB. To do this, look under device and make sure you have the correct drive selected. This should be your USB that you're installing to.

![Ventoy Drive Selection](https://github.com/Agreeable-f/Linux_Guide/blob/main/Images/ventoy_drive_Selected.png)

If it's not already shown there click the little down arrow on the right side of the device box and select your USB drive from the drop down.

Once you have your USB drive selected, click Install and let it do it's thing.

![Ventoy Install Button](https://github.com/Agreeable-f/Linux_Guide/blob/main/Images/ventoy_install_button.png)

When it's done the boxes "Ventoy in Package" and "Ventoy in Device" should match

![Ventoy Completed Screen](https://github.com/Agreeable-f/Linux_Guide/blob/main/Images/ventoy_completed.png)

Once that's finished, you're ready to put your ISO on your USB

<div id='isotoventoy'/>

### Putting Your ISO on your USB

Putting your ISO on your USB is quite simple. Open file explorer and go to where you downloaded your Fedora Linux ISO (probably in your downloads). Then, on the left find where your USB drive is. If there are two partitions or two USB drives showing up, you'll want the larger one, or the one NOT named "VTOYEFI". (There may be two showing up as one is the ventoy partition (VTOYEFI) which is what boots up so you can select what iso you want to use. The other, larger one, is where you will store your ISO's. The best part is you can add as many as you can fit on your USB.)

Now that you've located your USB drive, simply drag and drop the ISO from your downloads to your USB. {idk if it asks to move or copy but here's this in case. "if it asks you to move or copy, selecting copy will leave a copy behind in case you want it for later."}

You now have your ISO on your USB and you're ready for [Step 2.](https://github.com/Agreeable-f/Linux_Guide/wiki/Step-2.-Booting-into-Linux) No need to un-plug as we'll be using it shortly.
</details>