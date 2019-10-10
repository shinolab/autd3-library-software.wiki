## Requirements ##

* Hardware
  * AUTDv3
  * 24V DC power supply
  * Cat 5e ethernet cable (or superior one)
  * Windows PC (Linux and Mac are not supported by TwinCAT.)
* Software
  * Visual Studio 2019 or 2017
  * TwinCAT 3.1
  * CMake
  * Boost library
  * Eigen3 library

### Install ###

#### 1. Visual Studio 2019 ####

Download Visual Studio 2019 from the [official site](https://visualstudio.microsoft.com/vs/enterprise/) and install it.

Note that "**.Net desktop development**" and "**Desktop development with C++**" are required.
![screenshot.2](https://github.com/shinolab/autd3-library-software/wiki/images/screenshot.2.png)
```diff
# Sorry, the above image is in Japanese.
```

#### 2. TwinCAT ####

Install TwinCAT 3.1 XAE from the [official site](https://www.beckhoff.co.jp/english/default.htm) and install it.

**Note: Check TwinCAT XAE Shell install and uncheck Visual Studio Integration.**
![twincat](https://github.com/shinolab/autd3-library-software/wiki/images/twincat.png)

After installation, execute "C:\TwinCAT\3.1\System\win8settick.bat" as administrator.

#### 3. Eigen3 ####

Download the latest release of Eigen3 from the [official site](http://eigen.tuxfamily.org/index.php?title=Main_Page) and unzip it.
Then, place Eigen3 wherever you like.

Here, for example, I created a `Lib` folder directly under `C:\` and placed Eigen3 in `C:\Lib`.
![screenshot.4](https://github.com/shinolab/autd3-library-software/wiki/images/screenshot.4.png)

Finally, add this path (`C:\Lib\Eigen3` in this example) to the system environment variable PATH.

#### 4. Boost ####
  
Download the latest release of Boost from the [official site](https://www.boost.org/users/download/) and unzip it.
Then, place it wherever you like.
Here, for example, I placed it in `C:\Lib`.
  
Open command prompt, and input following commands.
```
cd C:\Lib\boost_1_70_0
bootstrap.bat
b2.exe toolset=msvc-14.2 link=static runtime-link=static,shared --build-dir=build/x64 address-model=64 -j8 install --includedir=C:\Lib\boost_1_70_0\include --libdir=C:\Lib\boost_1_70_0\stage\lib\x64
```
**Please adjust commands according to your installation folder and boost version you downloaded.**
 
Finally, create a system variable named `BOOST_ROOT` and add this install path (`C:\Lib\boost_1_70_0` in this example).
  
#### 5. CMake ####

Download CMake from the [official site](https://cmake.org/download/) and install it.

#### 7. AUTD Library ####

Open "git bash" wherever you like and input the following commands.

```
git clone https://github.com/shinolab/autd3-library-software.git -b v3.0.0
cd autd3-library-software
git submodule update --init --recursive
```

Then, please execute "autd3-library-software\client\build.ps1 or build.bat"
(If you use VS2017 or Win32, please see readme.)

After successful completion, 'autd3.sln' is generated under the 'build' folder.

Finnaly, copy "autd3-library-software\dist\server\AUTD.xml" to "C:\TwinCAT\3.1\Config\Io\EtherCAT\".

### Test ###

1. Connect AUTD Devices with a PC by cat 5e or superior cable. 
2. Supply 24V power to AUTD devices. A device consumes up to 2A.
3. Execute "autd3-library-software\dist\server\AUTDServer.exe".
    * You will be asked to enter the IP Address, but please enter without input anything.
    * ** You should execute AUTDServer every time the AUTD or PC is turned off or reconnected. **
4. (In the first time) License related errors will appear, so do not close "AUTDServer" and add License from the "TwinCATAUTDServer".
  ![screenshot.5](https://github.com/shinolab/autd3-library-software/wiki/images/screenshot.5.png)
   * Open SYSTEM → License as shown in the above image and click "7 Days Trial License ...". Then, enter the text that appears on the screen.
   * ** License expires in 7 days, but you can update it freely. **
   After adding license, close `AUTDServer.exe` and execute it again.

5. Open "autd3-library-software\client\build\autd3.sln" and press "Ctrl + F5" to execute the program.

## Troubleshooting ##

* **No devices were found**
    * Install `Compatible devices` in TwinCATAUTDServer.

    ![screenshot.6](https://github.com/shinolab/autd3-library-software/wiki/images/screenshot.6.png)  
    ![screenshot.7](https://github.com/shinolab/autd3-library-software/wiki/images/screenshot.7.png)

    * If there is nothing in this list, TwinCAT is not compatible with the network cards you use.