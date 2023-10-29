## Option 3. Ventoy

(each section for this section is available individually on the side bar, or by clicking the header for that section)

#### NOTE: Ventoy creates a [bootloader](#Term_Bootloader) on your USB drive that will allow you to select whatever ISO you want (as long as it's on the USB drive). It also allows you to quickly chose between whatever distro's ISO you have on your ventoy

<div id='dlventoy'/>

### [Downloading Ventoy](https://github.com/Agreeable-f/Linux_Guide/wiki/Getting-Ventoy)

Download link: https://github.com/ventoy/Ventoy/releases

You'll want the one with windows.zip at the end. As Ventoy gets updated the verison number will change. As of making this guide it's 1.0.94.

![Ventoy Download Button](https://github.com/Agreeable-f/Linux_Guide/blob/main/Images/ventoy_download.png)

Once you have Ventoy downloaded, You're ready to set it up for use

### Setting up Ventoy

There's a more informative guide on how to do this here: https://www.ventoy.net/en/doc_start.html

#### NOTE: The above guide doesn't cover things super in-depth so if you're a total novice it may be intimidating.


First, unzip the .zip that you downloaded. To do this open file explorer and find the .zip file you just downloaded (probably in your downloads). Right click on the file and click extract here.

![Extract here Menu]()

 This will make a folder named the same as the zip file. (If you don't see the .zip at the end don't worry. Go to the view tab at the top of file explorer, and click the "Show file extensions" check box. You should now be able to see the .zip)

(Optionally, If you want to be organized i suggest putting the ventoy folder in your documents folder for easy access. Now it won't get lost in your downloads.) 


Now plug in your USB drive and you're ready to [Use Ventoy](https://github.com/Agreeable-f/Linux_Guide/wiki/Using-Ventoy)

<div id='useventoy'/>

### [Using Ventoy](https://github.com/Agreeable-f/Linux_Guide/wiki/Using-Ventoy)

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

Once that's finished, you're ready to [put your ISO on your USB](https://github.com/Agreeable-f/Linux_Guide/wiki/Option-3.-Ventoy#putting-your-iso-on-your-usb)

<div id='isotoventoy'/>

### Putting Your ISO on your USB

Putting your ISO on your USB is quite simple. Open file explorer and go to where you downloaded your Fedora Linux ISO (probably in your downloads). Then, on the left find where your USB drive is. If there are two partitions or two USB drives showing up, you'll want the larger one, or the one NOT named "VTOYEFI". (There may be two showing up as one is the ventoy partition (VTOYEFI) which is what boots up so you can select what iso you want to use. The other, larger one, is where you will store your ISO's. The best part is you can add as many as you can fit on your USB.)

Now that you've located your USB drive, simply drag and drop the ISO from your downloads to your USB. {idk if it asks to move or copy but here's this in case. "if it asks you to move or copy, selecting copy will leave a copy behind in case you want it for later."}

You now have your ISO on your USB and you're ready for [Step 2.](https://github.com/Agreeable-f/Linux_Guide/wiki/Step-2.-Booting-into-Linux) No need to un-plug as we'll be using it shortly.