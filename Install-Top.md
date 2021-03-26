# Version

Latest version is v0.9.0

# Requirements #

* Hardware
  * AUTD3
  * 24V DC power supply
  * Cat 5e ethernet cable (or superior one)
* Software
  * Windows: you can use two EtherCAT Master software, SOEM, and TwinCAT, requiring the following software, respectively.
     * [Npcap](https://nmap.org/npcap/) (**WinPcap API-compatible mode**) or [WinPcap](https://www.winpcap.org/)
     * TwinCAT 
  
If you use TwinCAT on Windows, please also see [here](https://github.com/shinolab/autd3-library-software/wiki/How-to-install-AUTDServer).

# Setup Hardware #

1. Connect AUTD Devices with a PC by cat 5e or superior cable. 
2. Supply 24V power to AUTD devices. A device consumes up to 2A.

More hardware details are available [here](https://github.com/shinolab/autd3-library-software/wiki/Device-Information).

* **Please make sure that you have updated the firmware. The firmware files are in "autd3-library-software\dist\firmware"**.

# Setup Software #

## Pre-build binaries
Pre-build binaries for Windows, Linux, and macOS are available in [Github Release Page](https://github.com/shinolab/autd3-library-software/releases).

## Source Build

CMake version 3.12 or higher is required.

* Windows: 
    ```
    git clone https://github.com/shinolab/autd3-library-software.git --recursive
    ```
    Then, please run `autd3-library-software/client/build.ps1`. Visual Studio 2019 is also required.
* Linux/macOS:
    ```
    git clone https://github.com/shinolab/autd3-library-software.git --recursive
    cd autd3-library-software/client
    mkdir build && cd build
    cmake ..
    make
    ```
## For other programming languages

There are alternative implementation or wrappers for [Rust](https://github.com/shinolab/ruautd), [C#](https://github.com/shinolab/autd3sharp), [Python](https://github.com/shinolab/pyautd), and [Julia](https://github.com/shinolab/AUTD3.jl).

For more details, please refer to each repository.

## Example

Please refer to [example](https://github.com/shinolab/autd3-library-software/tree/master/client/example) and [example_soem](https://github.com/shinolab/autd3-library-software/tree/master/client/example_soem).

# [How to install TwinCAT](https://github.com/shinolab/autd3-library-software/wiki/How-to-install-AUTDServer)
  * Available in Windows only