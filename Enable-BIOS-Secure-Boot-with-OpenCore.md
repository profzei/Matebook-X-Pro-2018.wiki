## UEFI Secure Boot vs. Apple Secure Boot model

As reported on [OpenCore Configuration](https://github.com/acidanthera/OpenCorePkg/blob/master/Docs/Configuration.pdf) at Chapter 12.2, _OpenCore is designed to provide a secure boot chain between firmware and operating system. On most x86 platforms trusted loading is implemented via UEFI Secure Boot model. Not only OpenCore fully supports this model, but it also extends its capabilities to ensure sealed configuration via vaulting and provide trusted loading to the operating systems using custom verification, such as Apple Secure Boot._

What does it mean? Apple Secure Boot is **not equivalent** to UEFI Secure Boot i.e. the Secure Boot option which could be enabled in **BIOS** menu.

![Apple Secure Boot Model](https://dortania.github.io/OpenCore-Post-Install/assets/img/extension.e256de89.png)

## Apple Secure Boot
**Apple Secure Boot** is the technology used in Macs to verify the integrity of the operating system at boot: boot loader -> kernel -> snapshot of the system volume.
* If this check fails, macOS won't boot.
* Apple Secure Boot only works during the boot process: once macOS is running it no longer performs any function.
 
Apple defines 3 Secure Boot modes:
* **Full Security**:
   * Only allows to boot the installed operating system or another signed version of macOS in which Apple currently trusts.
   * It also checks the integrity of the installed version.
   * If the check fails, the system offers to reinstall macOS or boot from a different disk.
* **Medium Security**:
   * Checks that the installed version of macOS is legitimate but not the integrity of the system.
   * Lets you boot any signed version of macOS in which Apple has ever trusted.
* **No Security**: 
   * Other systems or versions different from those mentioned in the secure options are allowed.
   * There are no requirements on the boot operating system.

OpenCore has a `SecureBootModel` key that adjusts the **Apple Secure Boot** mode to make it similar to Macs. 

To achieve **Full Security** with OpenCore v. 0.7.2+, in `config.plist` you need to:
1. set `Debug -> DisableWatchDog` to `true`
2. set `NVRAM -> Add -> csr-active-config` to `<00000000>` and check if **SIP** is [properly enabled](https://developer.apple.com/documentation/security/disabling_and_enabling_system_integrity_protection) launching the command `csrutil status` in `Terminal` app
3. set `Misc -> Security -> DmgLoading` to `Signed`
4. set `Misc -> Security -> SecureBootModel` to 
   * `Default` (which is the failsafe value equivalent to `x86legacy`) or (for example) `j132` (which corresponds to `MacBookPro15,2` with minimum macOS 10.13.6) for macOS 11 Big Sur
   * `Default` or `x86legacy` for macOS 12 Monterey
5. set `Misc -> Security -> ApECID` to a non-zero random 64-bit integer (which allows using personalised Apple Secure Boot identifiers) generated with a cryptographically secure random number generator
6. set `Misc -> Security -> Vault` to `Secure` value and then vaulting OC files using the script in default `OC/Utilities/CreateVault` folder

In [OpenCore Configuration](https://github.com/acidanthera/OpenCorePkg/blob/master/Docs/Configuration.pdf) at Chapter 8.5 a list for valid values is reported:
* you can also set `SecureBootModel` to the value, from the list, that corresponds to the macOS version you want to boot
* you can always put the model that only supports the versions you need of macOS and not the previous ones
* remember that `SMBIOS` and `SecureBootModel` **do not need to match**: Apple Secure Boot model does not depend on the SMBIOS model so there is no point in trying to choose the same

It is up to you to decide whether enabling **Full Security** or not. Atm I **recommend** enabling **Medium Security** because it's easier to make changes to the `config.plist` and to the contents of the `EFI/OC` folder **without having to reapply vaulting to OC files every time**! 

For enabling **Medium Security**, please apply `steps 1 -> 4` mentioned above for **Full Security**.

If you would try now to enable **UEFI/BIOS Secure Boot** in your BIOS, you could not to boot your machine because you secured OpenCore boot phase but **OpenCore is not recognized yet as a trusted OS from your BIOS**!

## How to generate your own trusted keys


