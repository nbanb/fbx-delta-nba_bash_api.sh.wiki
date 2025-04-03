# Using this BASH library on a Microsoft WINDOWS computer

##### If you don't have a Linux/Unix or MacOS computer, maybe you don't have BASH. 
##### It's NOT an issue and you will be able to use this BASH library

###### Supported Windows:
- ###### Windows 10
- ###### Windows 11


<br />
The idea is to install a Linux system as a part of your Windows system. 

After installation, you can use Linux Operating System like an application of Microsoft Windows (like Firefox or Microsoft Word)

#### TO INSTALL DEBIAN 12 FOLLOW THIS STEPS:

- First, open a `cmd` as administrator:
On your desktop, press `WINDOWS key + R` and type `cmd`, select the just found `cmd` program, right click and select `open as administrator`. Or you can press `start` and type `cmd` in the opened start window, select the just found `cmd` program, right click and select `open as administrator`.  
- Second enable WSL2 (Windows Subsystem for Linux 2), type in your `cmd` window:
```cmd
cmd> dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
cmd> dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
cmd> wsl --set-default-version 2
```
- Third install Debian GNU Linux version 12 (type in you `cmd` window):
```cmd
cmd> wsl --list --online
cmd> wsl --install -d Debian12
```

You will be asked to define a user and password upon first start. This user will also be given sudo rights.

#### Now you have a new Debian 12 GNU Linux system installed "like an application" of Microsoft Windows.

For further details and documentation, please see: 
- https://wiki.debian.org/InstallingDebianOn/Microsoft/Windows/SubsystemForLinux
- https://learn.microsoft.com/fr-fr/windows/wsl/install

### You have BASH now so you can use the BASH library.
See: https://github.com/nbanb/fbx-delta-nba_bash_api.sh/wiki



