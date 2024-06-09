Depending on the version of [AirportItlwm.kext](https://github.com/OpenIntelWireless/itlwm/releases) or the **macOS release**, Wi-Fi may not automatically reconnect to known networks during system wake-up. **Toggle off / on** Wi-Fi device button makes the trick: but such a solution is **very annoying**!

For this reason it is possible to automate this procedure using [SleepWatcher](http://www.bernhard-baehr.de/) through [Homebrew](http://brew.sh/).

For installing SleepWatcher and its services, please, refer to step #13 and following [here](https://github.com/profzei/Matebook-X-Pro-2018/wiki/Undervolt-via-VoltageShift#how-to-install).

Here are the additional steps:

0. Command line to identify network service order:
```
/usr/sbin/networksetup -listnetworkserviceorder
```
1. Create a Sleep and Wakeup file in your home directory:
```
touch ~/.sleep && chmod 755 ~/.sleep
touch ~/.wakeup  && chmod 755 ~/.wakeup
```
2. Put the following script into `~/.sleep` to disable the wifi adapter:
```
#!/bin/bash
/usr/sbin/networksetup setairportpower en1 off
touch /tmp/sleep.log
cat > /tmp/sleep.log
echo "Sleeping: `date`" >> /tmp/sleep.log
echo `/usr/sbin/networksetup getairportpower en1` >> /tmp/sleep.log
```
3. Put the following script into `~/.wakeup` to re-enable the wifi adapter:
```
#!/bin/bash
sleep 10
/usr/sbin/networksetup setairportpower en1 on
echo "Waking Up: `date`" >> /tmp/sleep.log
echo `/usr/sbin/networksetup getairportpower en1` >> /tmp/sleep.log
```
4. You can see the most recent sleep/wake cycle in the `/tmp/sleep.log` file: 
```
cat /tmp/sleep.log
```

**Note** Your Wi-Fi device should be **en1**

**References**
* [Turn off Wi-Fi when macOS goes to sleep](https://blog.adriaan.io/turn-off-wifi-when-mac-goes-to-sleep.html)
* [Fix OSX battery draining on sleep due to wifi activity](https://gist.github.com/ziadoz/7bddcf346adb89da1e990126c9f82429)
* [A script to toggle WiFi in macOS](https://stackoverflow.com/questions/44372703/a-script-to-toggle-wifi-in-macos)