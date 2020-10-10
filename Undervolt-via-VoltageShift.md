### Introduction
It is possible to use `VoltageShift` from the **EFI folder** instead of disabling **SIP**. You need to use **specific version provided** here.

At the moment (i.e. 10 October 2020) `VoltageShift.kext` is compatible only with Catalina since macOS 11.0 Beta 9 appears to break all its functionality: in fact this kext should require upgrade by implementing the **DriverKit layer**; however, Big Sur and DriverKit are seen currently developing and under beta. As stated [here](https://github.com/sicreative/VoltageShift/issues/44), the program's author **sicreative** should try to upgrade this program when the Big Sur launch its stable release in October.

### Advantages for undervolting
This program is a command tool that supports Haswell and above CPUs for undervoltage.

Undervoltage can reduce heat and sustain Turbo boost longer, provide longer battery performance, although if done too much(mV) it may cause an unstable system.

This program does not provide a GUI interface because it loads the MSR driver only when apply, amend or read is done, after that the MSR driver will load and unload immediately for more security and lowest resource usage. 






after you test the settings well, you can use our tools to build the launchd for autorun on startup and maintaining the settings, please read below for more details.

