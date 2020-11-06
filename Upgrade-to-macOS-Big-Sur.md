## Requirements
For the installation you'll need a few things:  
* At least 12GB USB drive
* A Mac, a Hackintosh, or a VM running macOS to create the installation media
* The Big Sur EFI folder from the repository

## Download the installer
1. Download the [gibMacOs](https://github.com/corpnewt/gibMacOS) tool and open `gibMacOS.command`:
<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/BigSurInstallation1.png" alt="BigSurInstallation1.png">

2. Hit `M` to change Max macOS and then enter `10.16` to change the catalog to the one containing the Big Sur Installer.  
<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/BigSurInstallation2.png" alt="BigSurInstallation2.png">

3. Hit `C` and than choose `4` to change to the developer catalog.  
<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/BigSurInstallation3.png" alt="BigSurInstallation3.png">

4. Select the number which says Big Sur and hit enter to download it.  
<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/BigSurInstallation4.png" alt="BigSurInstallation4.png">

5. After it finished downloading open the `InstallAssistant.pkg` file that was downloaded. It's located in `gibMacOS/macOS Downloads/developer/XXX-XXXXX - Install macOS Beta` folder. This package will create the `Install macOS Big Sur Beta.app` in `/Applications` folder.  

Once it's done you should find your installer located in the `/Applications` folder:  
<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/BigSurInstallation5.png" alt="BigSurInstallation5.png">

## Create the installation media
Open Disk Utility and format your USB Drive as the following: 
* Name: MyVolume
* Format: macOS Journaled
* Scheme: GUID Partition Map  
<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/BigSurInstallation6.png" alt="BigSurInstallation6.png">

Once it finished formatting, open `Terminal` and type in:  
```sh
sudo /Applications/Install\ macOS\ Big\ Sur\ Beta.app/Contents/Resources/createinstallmedia --volume /Volumes/MyVolume
```
This will take around 10 minutes, so sit back and relax...

### Put EFI folder for installing macOS
For the last step before booting, you should put [new Big Sur compatible](https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/BigSur_OC_EFI_INSTALL.zip) EFI in EFI folder for USB-pen installation.
* Mount your EFI partition for USB-pen
* Place unzipped file on your EFI folder 
* *You can edit the config.plist and fill out the SMBios section*  

And now, after you done with everything, restart the computer and boot from `Install macOS Beta (external)`  
From now on this will be the same process as it was before. The installation will take around an hour.

As stated in [Dortania's Big Sur Guide](https://dortania.github.io/OpenCore-Install-Guide/extras/big-sur/) **if the installation stuck at Forcing CS_RUNTIME for entitlement DON'T RESTART YOUR COMPUTER it's totally normal!**: ~~in my case I don't report a similar issue!~~ present upgrading from Beta 4 to Beta 5

### Put EFI folder for booting macOS
After successful installation, before booting your system, you should put [new Big Sur compatible](https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/BigSur_OC_EFI_POST.zip) EFI in EFI folder for your disk.
* Mount your EFI partition
* Place unzipped file on your EFI partition
* *You can edit the config.plist and fill out the SMBios section* 

This is a screenshot from **macOS Big Sur Beta 4** - 20 August 2020
<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/BigSurInstallation7.png" alt="BigSurInstallation7.png">

## What is Different from Catalina

**Beta 4 installed on 20 August 2020**
* Almost everything is the same in case of functionality.
* ~~What's not working at the moment~~
   - ~~Battery indicator~~ Battery fixed
   - ~~Ambient Light Sensor Device~~ Ambient Light Sensor fixed

**Beta 5 installed on 22 August 2020**
* "Everything" seems to be working fine!

This is a screenshot from **macOS Big Sur Beta 5** - 22 August 2020
<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/BigSurInstallation8.png" alt="BigSurInstallation8.png">

**Beta 6 installed on 13 September 2020**
* "Everything" seems to be working fine!

**Beta 7 skipped**

**Beta 8 (20A5374i) installed on 23 September 2020**
* "Everything" seems to be working fine!

**Beta 9 (20A5384c) installed on 30 September 2020**
* "Everything" seems to be working fine!

**Beta 10 (20A5395g) installed on 15 October September 2020**
* "Everything" seems to be working fine!

**Beta 11.0.1 (20B5012d) installed on 28 October 2020**
* "Everything" seems to be working fine: wip for renewed ACPI support...

**Beta 11.0.1 Release Candidate (20B5022a) installed on 06 November 2020**
* "Everything" seems to be working fine: wip for renewed ACPI support...


## Credits
OpenCore Dortania [Big Sur Guide](https://dortania.github.io/OpenCore-Install-Guide/extras/big-sur/)