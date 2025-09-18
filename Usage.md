# Usage
## ADB / Fastboot / Bootloader
### Information:
ADB (Android Debug Bridge) serves as a communication interface between a computer and an Android device. It is used for debugging and file transfer.  
Fastboot is a command-line tool for the Android device bootloader, allowing custom firmware and other system images to be flashed.  
Both tools are highly useful for developers and advanced users when it comes to modifying and diagnosing Android devices.  

The bootloader is a program that loads the operating system when an Android device starts and verifies that the software is secure and authorized.  
Unlocking the bootloader bypasses this security check, enabling the installation of custom operating systems or software.  
This allows flashing of custom ROMs and other image files.  

---
### Connecting with ADB
Connect your device to your computer.  
1. Enable Developer Options.  
2. Look for **Build number** in the settings.  
3. Tap seven times on **Build number.** See **Build number.**  
![Build_nummer](https://github.com/user-attachments/assets/6301dbfb-2340-4a92-9c73-82917400f7d5)

4. Search for **Debug** in settings.  
6. Enable *USB debugging.*  
7. In USB settings, enable **File transfer.**  
8. Use the program to check whether a connection to ADB exists.  

---
### Rebooting into Fastboot
1. In the application, navigate through **Restart device** → **Reboot into Fastboot (from ADB).**  
2. Wait until your device enters Fastboot mode.  
3. Check if a Fastboot connection exists.  

## Preparations
1. Gather detailed information about your device and its chipset.  
2. Search for suitable custom ROMs, custom recoveries, or GSIs.  
3. Check whether *Project Treble* is supported on your device.  
4. Determine the partition scheme on your device (a/b devices or only-a devices).  
5. Back up your data locally and optionally to the cloud.  
6. Choose a custom ROM and download all necessary files for flashing.  
7. Read the developers’ instructions before flashing.  
8. Copy all files to be flashed into: ***~/Downloads/ROM-Install/***  

Some information about the device can also be found under Info. See **Fig. Info.**  
![info](https://github.com/user-attachments/assets/a3002da4-8a2a-4bbd-8829-cc4f76b2cce4)

***This only works if a device is connected to the computer and ADB is enabled.***  

---

## Backup
Backups protect you from data loss and are recommended before any flashing process. There are two types:  
- **Backup with root:** Partition images are copied and can later be reflashed.  
- **Backup without root:** **[Open Android Backup](https://github.com/mrrfv/open-android-backup)** is used. This is an open-source tool for Linux, also available for Windows.  

---
## Flashing:
### Custom ROMs
#### Info
Custom ROMs are modified versions of Android, providing additional features, performance improvements, or a different user interface.  
They replace the preinstalled Android and often include newer software versions or special tweaks not offered by the manufacturer.  

#### Installing a Custom ROM:
1. Download a custom ROM for your device.  
2. Boot your device into Fastboot mode.  
3. Unlock the bootloader.  
4. Flash the custom recovery and boot images:  
   - boot.img  
   - init_boot.img  
   - vendor_boot.img  
   - if required: dtbo.img  
5. Reboot into recovery (from Fastboot).  
6. Copy the custom ROM zip to your device.  
7. Tap **Install** and flash the zip.  
   - Enable **ADB sideload** in your recovery.  
   - Connect your device to your computer and copy the zip to ROM-Install.  
   - Under Flash: select **payload.zip0.** See **Fig. Payload.**  
![Flashen_payload](https://github.com/user-attachments/assets/cd85ed29-ef56-439a-ab89-28b138ad26ed)

8. Optionally, flash *Magisk (zip)* or *Google Services (if not included in the ROM).*  
9. Reboot your device.  

---  

### Generic System Image (GSI)
#### Info:
A GSI is an Android system image that requires Project Treble (see more info).  
They enable Android devices without official custom ROMs to manually run newer Android versions.  

#### Flashing a GSI:
1. Check if your device is Project Treble compatible.  
2. Download a suitable GSI.  
3. Prepare the images for flashing.  
4. Boot your device into Fastboot using the application.  
5. Unlock the bootloader. Some devices may not support Fastboot flashing.  

Two methods exist:  
- **Dirty flash**  
- **Clean flash**  

##### Clean Flash:
1. Erase all user data.  
2. Flash the system image. See **Fig. GSI.**  
![system](https://github.com/user-attachments/assets/fdc8838a-8d5d-4706-b884-cbc0b390a725)

3. If necessary, flash a vbmeta.img.  
4. Reboot your device.  

##### Dirty Flash:
After a **dirty flash**, user data remains intact, but not every GSI will boot.  
1. Flash the system image. See **Fig. GSI.**  
![system](https://github.com/user-attachments/assets/efe237d0-feb4-44ea-84a5-d94fac33d8f9)

2. Reboot your device.  

It is also possible to flash the system image into the inactive slot.  
Notes:  
- This only works on devices with a/b partitioning.  
- After flashing, you must switch to the newly flashed slot.  

1. Check which slot is currently active.  
2. Flash the image as described above, but into the inactive slot. See **Fig. GSI.**  
![system](https://github.com/user-attachments/assets/e1a0d019-c3b3-4588-9b06-34679e42bc95)

3. Under **Prepare Flash** → select **Set active slot** and choose the inactive one.  
***Example:***  
- *active slot:* **b**  
So you must set **a** as active.  

---  

### Recovery
#### Info:
The recovery mode is a special boot menu on Android devices for system maintenance and recovery.  
It allows functions such as factory reset, installing updates, and other basic tools to restore the system.  

Custom recoveries provide far more features than stock recoveries from the manufacturer, which typically only include basic tools.  

#### Flashing a Recovery:
1. Check if there is a custom recovery for your device.  
2. Download the matching recovery image.  
3. Prepare the images for flashing.  
4. Boot your device into Fastboot mode.  
5. Unlock the bootloader. Some devices may not support Fastboot flashing. Research your chipset and device first.  
6. Flash the recovery image with the application.  
   - On a/b devices, flash the **recovery.img** as **boot.img** into both slots. See **Fig. Recovery in Boot.**  
![boot_reco](https://github.com/user-attachments/assets/19252a98-b723-4489-b7ca-1d5403be2a2c)

7. Boot your device into recovery.  

---
### Rooting
#### Info:
Rooting Android devices grants the user superuser rights, giving full access to Android.  
This allows uninstalling preinstalled apps, modifying system settings, and installing special apps that require elevated permissions.  
With these powerful rights also comes significant risk, as users or apps could damage the system.  

**[Magisk](https://github.com/topjohnwu/Magisk)** is an open-source toolkit for Android customization, including:  
- **MagiskSU:** Provides root access for apps.  
- **Magisk Modules:** Modify read-only partitions by installing modules.  
- **MagiskBoot:** Comprehensive tool for unpacking and repacking Android boot images.  
- **Zygisk:** Injects code into all Android app processes.  

#### Rooting with Magisk:
1. Install the Magisk APK on your device.  
2. Launch Magisk and choose **Install Magisk.**  
3. Select a **Boot image (boot.img)** for your device and let Magisk patch it. (Boot images are usually found online, but *be careful!*).  
4. Copy the patched boot image to your computer.  
5. Rename the image to **boot.img** or let the application prepare it.  
6. Boot your device into Fastboot.  
7. Flash the boot image for your device type. See **Fig. Rooting.**  
![boot_root](https://github.com/user-attachments/assets/9105bb0f-e72c-492d-9d80-9d0c43202dcd)

8. Reboot your device. Magisk should now provide root access.  
