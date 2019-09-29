_Required skills: BIOS Setup, advanced user_


_Please, repeat this stage for each server you have_


_This installation stage is described for standalone mode, so provide a temporary connection of keyboard, mouse and screen for such purpose_


_DHCP is preferrable for the stage_


# Which operating system shall be installed on your Web server?

Any POSIX compatible operating system can be used for your simulation process. You can check whether your operating system is POSIX compatible using [the following list](https://en.wikipedia.org/wiki/POSIX#POSIX-oriented_operating_systems).

## Installation of simulation environment under Windows

We are sorry but Windows is not POSIX compatible which means that the vis-brain will not be launched under Windows. The main problem is the vis-brain may interact with the hardware through the operating system. It talks to the operating system using a special language described by POSIX standards. If the operating system is not POSIX compatible it can't understand everything the program tells to it and can't perform any vis-brain's request. The vis-brain will fail to work.

If Windows is installed on your primary or secondary server we recommend to completely remove it from the server. Such a remove will clear all programs installed under Windows as well as all data stored on the same logical disk as Windows installed.

If you need to work under Windows and simulate you can't work in standalone mode. This means that the simulation will be provided on some computer while you will work on another one.


## Linux Ubuntu Desktop: for standalone simulations
If you intend to work on the same PC as the simulation starts Linux Ubuntu Desktop is your option. This is very comfortable but:
* It requires 3 GB operating memory for the graphic environment. Hence, the resources were spent not rationally;
* Simultaneous working and simulation will slow the simulation process. Even in the absence of such a working the graphic shell will also slow the simulation process.
* Linux Ubuntu Desktop have no pre-installed network tools. When working under this operating system you must install network tools separatedly. Use Google to look for information about it.

Hence, we don't recommend to install Linux Ubuntu desktop and perform remote simulations

## Linux Ubuntu Server: for remote simulations
Linux Ubuntu Server requires just 256 MiB of operating memory and 1.5 GiB hardware. It doesn't slows the simulation process. However it doesn't have pre-installed graphic enviromnent which means the following:
* you can't use GUI interface via HTTP protocol when working in standalone mode. In remote mode GUI is OK but in standalone mode GUI is impossible;
* usage of another simulation programs will be restricted:

NEURON: with `-nogui` option only

NEST: no restrictions

Brain (by A.V.Chizhov): no chances to start

Custom-made MATLAB application: no chances to install MATLAB;
* you can't work and simulate simultaneously
* to work or administrate the Server you need your Linux skills

Our recommendation is to install Linux Ubuntu Server and don't simulate in standalone mode.

# Installation process
## Downloading and creating boot disk

First of all download the latest version of Linux Ubuntu using th [following this link](https://ubuntu.ru/get). Download an image of the Linux installation disk. Download the newest version. Please, don't download and install 32-bit OS since it will not allow you to use more than 4 GiB of operating memory.

When an image is uploading prepare an empty 8-16 GiB flash card, download and install the program for writing ISO images into flash (we recommend [PowerISO](https://www.poweriso.com/) for this reason. Use PowerISO to create bootable flash drive.

On the next stage you will say your Windows goodbye, so backup all important data stored on windows root disk (including My Documents, Desktop) since they will be lost during Linux installation.

## First installation steps

1. Reboot your PC.
2. Enter your BIOS setup and adjust boot from the flash card first and boot from your hard disk drive second.
3. Wait until your Linux Ubuntu Server Installation will load. Choose the Installation option in the menu.

## The following installation steps

They depend on the current version of your operating system. Probably you will be asked for:
1. Choosing the language.
2. Setting your network properties.
3. Making partitions on your hard disk. At least, two partitions shall be made: one is for the operating system and another one is for SWAP.
4. Try it!

[Previous](https://github.com/serik1987/vis-brain/wiki/Hardware-installation) [Content](https://github.com/serik1987/vis-brain/wiki/Installation)