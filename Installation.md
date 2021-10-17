## Preparing your computer

Before installing macOS, you'll have to prepare your computer:
1. **Backup everything you need**!
2. If you're dual booting with Windows:
   1. **Disable BitLocker** if you have it enabled already
   2. Download a free disk partitioning tool:
      - Resize your `C:` partition to leave at least 80 - 100 GB at the end of your NVMe SSD
      - In case the `EFI` partition is less than 200 MB, make it larger by shrinking the Windows partition
      - Create an **empty FAT32 partition** in the free space you made: this step is crucial since macOS doesn't see "empty" space and therefore you need to format it as `APFS` filesystem later on
3. Reboot and make sure you can boot into Windows

## Installing macOS

Please follow the [**OpenCore Guide by Dortania**](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/) properly, and read it fully since it is continuously updated!
