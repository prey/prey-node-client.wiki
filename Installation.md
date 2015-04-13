# Installation

## Download

You can get the latest version of the node client in our [download page](https://preyproject.com/download). The installers are available for both 32 and 64 bit architectures. Please, make sure you download the version that corresponds with the architecture of your Operating System. 

### Operating System Architecture
If you need help identifying your Operating System architecture, here's how:

- [Windows Vista](http://windows.microsoft.com/en-us/windows/32-bit-and-64-bit-windows#1TC=windows-vista)
- [Windows 7](http://windows.microsoft.com/en-us/windows/32-bit-and-64-bit-windows#1TC=windows-7)
- [Windows 8 and 8.1](http://pcsupport.about.com/od/windows-8/a/windows-8-64-bit-32-bit.htm)
- [Mac OS X](http://www.wikihow.com/Determine-If-You-Are-Running-the-32-Bit-or-64-Bit-Kernel-in-Mac-OSX)
- [GNU/Linux](http://www.howtogeek.com/198615/how-to-check-if-your-linux-system-is-32-bit-or-64-bit/)

## Supported operating systems

- Windows: Windows XP Professional, Windows Vista, Windows 7, Windows 8, Windows 8.1
- Mac OS X: Lion (10.7), Mountain Lion (10.8), Mavericks (10.9), Yosemite (10.10)
- Ubuntu: All currently supported versions by Canonical
- Other GNU/Linux: 

## Upgrading from Prey Bash Client

The installation process takes care of uninstalling and cleaning any traces of previous versions of Prey installed in your system, including the [bash client](https://github.com/prey/prey-bash-client/). This applies for both the attended and unattended installation processes, the latest being very handy when it comes to upgrading from the bash client to the node client in a huge amount of devices.

## Installing Prey

Regardless of the Operating System, the installation process is very straight-forward. Just execute the installer and follow the instructions. After you're done, the Prey configurator will open up and let you enter your authentication credentials.

## Re-installing Prey

## Unattended install

### Windows

Download the latest version of Prey (MSI installers are available on demand for Pro users), run the command prompt as an administrator, and follow the instructions bellow.

Important: Please reboot after installing Prey.

Both the  MSI and the NSIS .exe packages support silent installation. Unlike the OS X version, the verification is done after the files have been copied, and there's a difference in the behaviour between theMSI and the EXE, as described below. The commands are:

```
msiexec.exe /i prey-windows-1.X.X-x64.msi /lv installer.log /q AGREETOLICENSE=yes API_KEY=foobar123
```
The  /q parameter can be changed to /qn+, in which case a window is shown at the end of the process showing whether the installation succeeded or not.

In order to disable  API_KEY validation, and to simply copy it to the `prey.conf` file (useful when installing without and Internet connection), add the `SKIP_VALIDATION=yes` parameter.

```
msiexec.exe /i prey-windows-1.X.X-x64.msi /lv installer.log /qn+ AGREETOLICENSE=yes API_KEY=foobar123 SKIP_VALIDATION=yes
```
And for the  EXE package:

prey-windows-1.X.X-x64.exe /S /API_KEY=foobar123
The difference between these two methods is that:

The MSI package will fail and rollback the installation if it's unable to verify the API_KEY, either because it is invalid or there was a connection error.
The EXE package, however, will not fail and finish the installation. This allows running the command afterwards or opening the GUI to finish the installation correctly.
So basically we can choose any of the two behaviours based on the requirements of a specific user. The EXE package is mostly intended for regular users (i.e. not corporate deployments), however we thought it would be good to have the  API_KEY option anyway.

The  EXE installer already performs a check if a pre-1.x config file is found, so basically the account authorize logic was already there.

### Mac OS X

http://docs.preyproject.com/article/63-how-to-mass-deploy-prey-for-mac-os-x

### GNU/Linux

http://docs.preyproject.com/article/27-how-to-mass-deploy-prey-for-linux
## Mass deployment

### Windows

### Mac OS X

## Configuring Prey

### Windows

### Mac OS X

### GNU/Linux