# 🔥CAUTION🔥 

* TwinCAT is not compatible with **Hyper-V** and **Virtual Machine Platform**
* If you are using WSL2, these features may be enabled
  * You can disable them using the following commands, using Powershell as administrator
  ```
  Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-Hypervisor
  Disable-WindowsOptionalFeature -online -featurename VirtualMachinePlatform
  ```

# Install

1. Download TwinCAT 3.1 XAE from the [official site](https://www.beckhoff.co.jp/english/default.htm) and install it. **Note: Check TwinCAT XAE Shell install and uncheck Visual Studio Integration.**

    ![twincat](https://github.com/shinolab/autd3-library-software/wiki/images/twincat.png)

2. After installation, execute "C:\TwinCAT\3.1\System\win8settick.bat" as administrator.

3. Copy "dist\AUTDServer\AUTD.xml" to "C:\TwinCAT\3.1\Config\Io\EtherCAT\".

4. Execute "dist\AUTDServer\AUTDServer.exe".
    * You will be asked to enter the IP Address. Please input the IP address of PC connected to AUTD (blank means localhost.)
    * **You should execute AUTDServer every time the AUTD or PC is turned off or reconnected.**
5. (In the first time) License related errors will appear, so do not close "AUTDServer" and add License from the "TwinCATAUTDServer".
    * Open SYSTEM → License as shown in the above image and click "7 Days Trial License ...". Then, enter the text that appears on the screen.
    * **License expires in 7 days, but you can update it freely.**
  ![screenshot.5](https://github.com/shinolab/autd3-library-software/wiki/images/screenshot.5.png)
6. After adding the license, close `AUTDServer.exe` and execute it again.
