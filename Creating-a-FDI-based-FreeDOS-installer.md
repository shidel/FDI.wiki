### Creating a FDI based FreeDOS installer from scratch
_(The easy way)_
***
Starting with _**FDI Preview 17**_, creating a FDI based build environment for deploying a customized release of _**FreeDOS 1.2+**_ is very easy. These instructions are for a _**Macintosh**_ using _**VirtualBox**_. However, the entire process can be ported without to much difficulty to other operating systems and virtual machine environments. The whole process takes under 10 minutes. You can follow these instructions or watch the Youtube video [Building a FreeDOS 1.2+ Release](https://youtu.be/rKAq7HEQ1oE).
### The FDI Build Environment
Let's assume you already have downloaded and installed [VirtualBox](https://www.virtualbox.org).

Now, head on over to <http://up.lod.bz/FDI> and download the latest Floppy image and at least one USB stick image. You will probably want both the [512mb](http://up.lod.bz/FDI-USB.zip) and the [32mb](http://up.lod.bz/FDI-SLIM.zip) images. 

Extract all those zip files and move all of their files into the same directory. Avoid just using **FDI**, it can cause you problems later. Call it something like **FDIDEV**. 

Now, we will need two floppy images. So, copy the **FDI.img** floppy image to **FLOPPY.img**. 

Start VirtualBox.

* Create a new virtual machine
  * Call the new VM **_FreeDOS Builder_**<br>
  * Use existing virtual drive **_FDI-USB.img_** 
  * Select storage and the **Controller: IDE**
  * Add a **hard drive**, as a **fixed disk**, with the name **FreeDOS Builder**, of type **vmdk** with a size of **2gb**.
* Let FDI partition the new blank drive.
  * Boot the virtual machine and let the **FreeDOS** install program start.
  * Pick the **English** language
  * Select **Continue with the install**
  * FDI will ask if you want to partition drive **D:**, please do so. And then select **reboot**.
  * Once the virtual machine restarts, **FDI** will once again prompt for your language.
  * Pick the **English** language
  * Now, do not continue. **Exit to DOS**.
* Install/Convert then blank drive to the build environment.
  * From the command line type **_fdidev_** and press **RETURN**
  * Ignore the _WARNING_ and press **RETURN**
  * Type **_yes_** and press **RETURN**
  * Wait a couple minutes for the _FDI Build_ environment to be installed and configured.
  * The Virtual Machine will power off when finished.
  * We are almost done. :-)
* Fix the drive boot order
  * With the VM powered off.
  * Go into the virtual machines **_System_** settings. 
  * Make the **Hard Disk** first.
* Adjust the drive images
  * With the VM still powered off.
  * Go back into the virtual machines **_Storage_** settings. 
  * Remove the **FDI-USB** image. 
  * Make the remaining hard drive **IDE Primary Master** _(Build Environment)_
  * Make the CD-ROM **IDE Secondary Slave** or remove it.
  * Add the **_32mb_** (_SLIM_) USB image as **IDE Primary Slave** _(Slim USB Image)_
  * Add the **_512mb_** USB image as **IDE Secondary Master** _(Big USB image)_
  * Make the **Floppy Device 0** to use the **_FLOPPY.img_** image. _(Normal Boot Floppy)_
  * Add a second floppy device using the **_FDI.img_** image. _(El Torito CD Boot Floppy)_
     
You now have a _FDI_ based build environment that can reproduce the FreeDOS 1.2+ Floppy, Slim USB, USB and El Torito floppy images with any customizations you need. However, there is one more tweak you should make on
a _Macintosh_. With _VirtualBox_ closed, locate the virtual machine and rename the _FreeDOS Builder-flat.vmdk_ file to use the **_img_** extension and edit it's reference in the _FreeDOS Builder.vmdk_ settings file to use the renamed file. When the virtual machine is **powered off**, this will allow you to mount the virtual drive that contains all of the _FreeDOS_ source packages by just double-clicking the **_img_** file.

### Building the FreeDOS images
Here comes the hard part.
* Boot your _FDI Build_ virtual machine.
* Type **_mkfdi all off_** and press **return**.
* Wait a while.
* Wait a little more.
* Once completed, the virtual machine will shutdown.
* Except for the _CD image_ your done

The image files in that **FDIDEV** directory you made have been updated.     