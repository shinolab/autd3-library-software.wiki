## Requirements ##

* Hardware
  * AUTDv3
  * 24V DC power supply
  * Cat 5e ethernet cable (or superior one)
* Software
  * If Windows:
     * Visual Studio 2019 or 2017
     * WinPcap
  * CMake (version 3.10 or higher)
  * Eigen 3 Library
  
If you use TwinCAT on Windows, please also see [here](https://github.com/shinolab/autd3-library-software/wiki/Install(v3.0.0)).

## Setup Hardware ##

1. Connect AUTD Devices with a PC by cat 5e or superior cable. 
2. Supply 24V power to AUTD devices. A device consumes up to 2A.

More hardware details are available [here](https://github.com/shinolab/autd3-library-software/wiki/Device-Information).

* **Please make sure that you have updated the firmware. The firmware files are in "autd3-library-software\dist\firmware"**.

## Install software ##

### Windows ###

#### 1. Visual Studio 2019 ####

Download Visual Studio 2019 from the [official site](https://visualstudio.microsoft.com/vs/enterprise/) and install it.

Note that "**.Net desktop development**" and "**Desktop development with C++**" are required.
![screenshot.2](https://github.com/shinolab/autd3-library-software/wiki/images/screenshot.2.png)
```diff
# Sorry, the above image is in Japanese.
```

#### 2. Eigen3 ####

Download the latest release of Eigen3 from the [official site](http://eigen.tuxfamily.org/index.php?title=Main_Page) and unzip it.
Then, place Eigen3 wherever you like.

Here, for example, I created a `Lib` folder directly under `C:\` and placed Eigen3 in `C:\Lib`.
![screenshot.4](https://github.com/shinolab/autd3-library-software/wiki/images/screenshot.4.png)

Finally, add this path (`C:\Lib\Eigen3` in this example) to the system environment variable PATH.

#### 3. CMake ####

Download CMake from the [official site](https://cmake.org/download/) and install it.

#### 4. Winpcap ####

Download Winpcap from the [official site](https://www.winpcap.org/install/default.htm) and install it.

#### 5. AUTD Library ####

Open "git bash" wherever you like and input the following commands.

```
git clone https://github.com/shinolab/autd3-library-software.git -b v3.0.2
cd autd3-library-software
git submodule update --init --recursive
```

Then, please execute "autd3-library-software\client\build.ps1 or build.bat"
(If you use VS2017 or Win32, please see readme.)

After successful completion, 'autd3.sln' is generated under the 'build' folder.

### Linux ###

```
sudo apt-get install libeigen3-dev
git clone https://github.com/shinolab/autd3-library-software.git -b v3.0.2
cd autd3-library-software
git submodule update --init --recursive
cd client
mkdir build
cd build 
cmake ..
make
sudo example_soem/simple_soem
```

### MacOSX ###

```
brew install eigen
git clone https://github.com/shinolab/autd3-library-software.git -b v3.0.2
cd autd3-library-software
git submodule update --init --recursive
cd client
mkdir build
cd build 
cmake ..
make
sudo example_soem/simple_soem
```