
* Install gcc-arm-none-eabi: `sudo apt-get install gcc-arm-none-eabi`, or download from https://launchpad.net/gcc-arm-embedded/4.7
* Install OpenOCD: `sudo apt-get install openocd`
* Download the latest Eclipse for C/C++ dev from https://eclipse.org/downloads/packages/
* Once installed go to the Help -> Eclipse Marketplace and search for Gnu Arm
* Install the Gnu Arm package, accepting the unsigned contents
* Restart eclipse
* File -> import -> Existing Projects into Workspace (May be a better way here!)
* Navigate to the PSDR/Source directory and add it.
* hit Build All

You should end up with PSDR/Source/Debug/PSDR.hex  which is the firmware to load

To load it we need to install ST-Link

        git clone https://github.com/texane/stlink.git
        cd stlink
        mkdir build; cd build; cmake ../
        make -j4
        sudo make install
        sudo ldconfig

Then you can load the firmware to the PSDR by connecting up the ST-Link v2 dongle as specified $SOMEWHERE, and flash it with:

`st-flash --format ihex write ~/workspace/PSDR/Debug/PSDR.hex`


I've not been able to install the Zylin Embedded CDT into eclipse, it's not in the marketplace, and the current version as at 2016-12-31 doesn't work with the latest eclipse. I think that's for when you need to run GDB over the running code directly on the PSDR. It's not needed to compile a working firmware.