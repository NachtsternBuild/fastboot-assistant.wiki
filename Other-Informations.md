# Further information
## Project Treble
Project Treble is an Android initiative from Google that separates operating system and hardware components.
This makes it easier for manufacturers to provide updates, as Android is independent of chipset-specific drivers.
This simplifies the adaptation of custom ROMs for all devices and opens up the possibility of using GSIs.

## A/B partitioning
The A/B partitioning scheme uses two system partitions for seamless updates through switching, offering greater security and continuous operation.
The name comes from the fact that there are two copies of the operating system, between which the system switches with each update.
The Only-A scheme has only one partition, allowing for easier management, but is more prone to errors during updates.

## System-as-root
System-as-root is an Android mechanism in which the system image is mounted as the root file system.
This improves the separation of system and vendor partitions, increases security, and facilitates system updates and permission management.

## Kernel
The kernel is the core of an operating system that communicates directly with the hardware and manages resources such as the CPU, memory, and devices.
The kernel forms the interface between the hardware, applications, and the rest of the system and ensures secure and efficient execution.
Android versions are only compatible with certain kernel versions; if they are incompatible, Android will not start.

---
# Important images
## boot 
This is where the kernel and other important files that the device needs to start up are located.

## vendor
These images contain device-specific files.

## system
This part contains the main part of the Android system.

## dtbo
This is a partition that stores the device tree of the device. This is essential for communication between the hardware and the bootloader and kernel.

## super
This is a partition that encompasses all other partitions on devices with dynamic partitions. However, it only occurs on devices with dynamic partitions.
This means that the partition size is not fixed, but can be easily adjusted. 
The bootloader is excluded.

## preloader
This image contains the bootloader. This is essential for the Android device to start up at all.

## vbmeta
*vbmeta* ensures that the boot process of Stock Android runs safely. Some custom ROMs can only be started if a new vbmeta image has been flashed.

## userdata
This image contains all user data. This is usually created by updates with root.