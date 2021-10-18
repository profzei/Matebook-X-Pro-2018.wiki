## Preparing your computer

Before installing macOS, you'll have to prepare your computer:
1. **Backup everything you need**!
2. If you're dual booting with Windows:
   * **Disable BitLocker** if you have it enabled already
   * Download a free disk partitioning tool:
      - Resize your `C:` partition to leave at least 80 - 100 GB at the end of your NVMe SSD
      - In case the `EFI` partition is less than 200 MB, make it larger by shrinking the Windows partition
      - Create an **empty FAT32 partition** in the free space you made: this step is crucial since macOS doesn't see "empty" space and therefore you need to format it as `APFS` filesystem later on
3. Reboot and make sure you can boot into Windows

## Installing macOS

Since it is continuously updated, please follow the [**OpenCore Guide by Dortania**](https://dortania.github.io/OpenCore-Install-Guide/) properly as your reference!

Here are the main steps to quickly **adapt** the content of each [**EFI release**](https://github.com/profzei/Matebook-X-Pro-2018/releases)'s `config.plist` for installing macOS:

4. [Create an installation media](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/)
5. Download the [latest EFI folder](https://github.com/profzei/Matebook-X-Pro-2018/releases) and copy it into the `ESP` partiton i.e. `EFI` partition on your USB bootable installer
6. Here are the changes you need to make for a minimal `config.plist`:


