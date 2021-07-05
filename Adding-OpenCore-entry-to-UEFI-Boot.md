In case you need to add an **OpenCore** entry to the **UEFI Boot menu**, please follow the instructions below:
1. Boot to Windows and [mount/access your **EFI** partition](https://github.com/profzei/Matebook-X-Pro-2018/wiki/Handle-EFI-partition-from-Windows)
2. Download [**BOOTICE**](https://github.com/profzei/Matebook-X-Pro-2018/blob/master/Wiki/Bios/BootIce_v1.3.4.0.zip) (by Pauly) from my local repository
3. Unzip it, select the `x64` version and run it with **administrator privileges**
4. Select the `UEFI` tab, and click `Edit boot entries`:

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/Bootice_01.png" width="50%" alt="BootIce01">

5. Create a new boot entry selecting `Add` in the left-side menu and point it in the new file browser to `OpenCore.efi` in the `OC` folder on the **EFI partion**

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/Bootice_02.png" width="60%" alt="BootIce02">

6. Now the `Media file` entry is filled with `\EFI\OC\OpenCore.efi`
7. Edit the `Menu title` entry with `OpenCore` and then click on `Save current boot entry` button saving changes

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/Bootice_03.png" width="60%" alt="BootIce03">

8. Click `Up` in the left-side menu to move the new entry to the top, and then close the window (`Close` button)

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/Bootice_04.png" width="60%" alt="BootIce04">

9. You will now have both **OpenCore** and **Windows Boot Manager** on the **F12 Menu**.