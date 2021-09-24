With the latest update and inclusion of `SSDT-KBD.aml` not only standard shortcuts for brightness and audio control are working but we are now able to reconfigure the shortcuts to custom settings.

This is the actual map for shortcuts:
- **F1** brightness down
- **F2** brightness up
- **F4** audio mute/unmute
- **F5** audio volume down
- **F6** audio volume up
- **F7** remapped as **F16** (shortcut key for toggling microphone between mute and unmute)
- **F9** remapped as **F17** (shortcut key for toggling Wi-Fi device between on and off state)
- **F10** remapped as **F18** (shortcut key for Launchpad)

## How to create a Workflow with Automator

1. Open **Automator** via macOS’s Spotlight:
   - Press: `⌘ + spacebar`
   - Type: `Automator.app` and press `Enter`
2. Within the **Automator** menu bar, click on `File` and select `New`

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/mic_toggle01.png" width="70%" alt="The Automator Menu bar when creating a New document">

3. Select `Quick Action` by clicking on the cog icon and then click the `Choose` button to get started

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/mic_toggle02.png" width="70%" alt="The Automator quick document modal">

4. Now you should see the `Quick Action` wizard:

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/mic_toggle03.png" width="70%" alt="A default view of the Quick Action modal inside Automator">

5. In the first drop-down, select `no input`

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/mic_toggle04.png" width="70%" alt="How the Quick Action wizard should look after selecting no input">

6. Now apply focus to the search bar inside of **Automator**. Here we will filter for the `Quick Action` we need:
   - Click in the search bar
   - Type: `Run Applescript`

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/mic_toggle05.png" width="70%" alt="Filtering available Actions inside of Automator">

7. Once you have filtered the **Actions**, double-click on `Run AppleScript`

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/mic_toggle06.png" width="70%" alt="The default view when you select Run AppleScript from the available Actions">

## Script for toggling microphone between mute and unmute

8. Inside of the **AppleScript** action, delete all of the default **AppleScript**

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/mic_toggle07.png" width="70%" alt="The Quick Action wizard after the default AppleScript has been removed from the Run AppleScript action">

9. Copy the following **AppleScript** to your **Clipboard** and paste it into the `Run AppleScript` action within **Automator**
```
on getMicrophoneVolume()
  input volume of (get volume settings)
end getMicrophoneVolume
on disableMicrophone()
  set volume input volume 0
end disableMicrophone
on enableMicrophone()
  set volume input volume 100
end enableMicrophone

if getMicrophoneVolume() is greater than 0 then
  disableMicrophone()
else
  enableMicrophone()
end if
```

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/mic_toggle08.png" width="70%" alt="The Run AppleScript action once it has been updated with the mic-toggle AppleScript">

10. Save Your **Automator** Workflow:
   - With **Automator** open, go to the **Automator** menu bar
   - Click `File` and then click `Save`
   - The Save modal will open inside **Automator**. Save the workflow as `mic-toggle` and click `Save`

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/mic_toggle09.png" width="70%" alt="Saving the Workflow as mic-toggle">

## Script for toggling Wi-Fi device between on and off state

8. Inside of the **AppleScript** action, replace `(* Your script goes here *)` with the following contents:
```
set device to do shell script "networksetup -listallhardwareports | awk '$3==\"Wi-Fi\" {getline;print}' | awk '{print $2}'"

set power to do shell script "networksetup -getairportpower " & device & " | awk '{print $4}'"

if power is equal to "on" then
    set power to "off"
else
    set power to "on"
end if

do shell script ("networksetup -setairportpower " & device & " " & power)
```

9. Save the Service `⌘ + S`
10. Enter a proper name `wifi-toggle` for the Service and click `Save`

## Granting Permissions to Automator

By default, **Automator** does not have permission to run actions. In order for `mic-toggle` or `wifi-toggle` to work correctly, we need to grant **Automator** access to do so.

11. Open the `Security & Privacy` Settings
12. Within `Security & Privacy` settings, click on the lock icon located at the bottom-left of the modal window
13. Provide your credentials so you can allow changes to **Automator**’s permissions
14. Once you have unlocked the `Security & Privacy` settings, click on **Accessibility** from the selection box on the left side of the modal window

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/mic_toggle10.png" width="50%" alt="Selection of Accessibility within the Security & Privacy modal on macOS">

15. Next, locate the `+` sign under the selection box on the right side of the `Security & Privacy` settings modal and click it
16. Within the **Finder** modal that opens, navigate to the **Applications** directory
   - Once there, locate **Automator**.app and click it
   - Once **Automator**.app is selected, click the `Open` button

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/mic_toggle11.png" width="70%" alt="Selecting Automator app">

17. Validate that **Automator** shows up under the applications you want to allow to control your computer: **Automator** now has permission to run our AppleScript. Close that modal and lets create our keyboard shortcut.

## Configuring the Keyboard Shortcuts

18. Open the **Keyboard Settings**
   - Once the **Keyboard Settings** modal opens, click the `Shortcuts` button
   - In the left selection box, click `Services`
   - In the right selection box, scroll down until you find `mic-toggle` / `wifi-toggle`

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/mic_toggle12.png" width="70%" alt="mic-toggle showing up as a Service inside of the Shortcuts section of macOS Keyboard Settings modal">

19. Add the Shortcut:
   - Click on `mic-toggle` / `wifi-toggle` service from within the keyboard settings
   - Click the `Add Shortcut` button
   - Press `F7` / `F9` key respectively for `mic-toggle` and `wifi-toggle`
20. Test the integration: to test that it works, if you press the keyboard shortcut, you will see a cog icon in the macOS Menu Bar.

<img src="https://github.com/profzei/Matebook-X-Pro-2018/raw/master/Wiki/Images/mic_toggle13.png" width="50%" alt="The cog icon represents Automator is doing work">

## Assign a keyboard shortcut to Launchpad

Launchpad can be a powerful app launcher, but it requires that you move the cursor over to its icon in the **Dock** and click it to start. But you can assign a keyboard shortcut to do this.

21. In `System Preferences` -> `Keyboard` -> `Shortcuts`
   - Choose `Launchpad & Dock` on the left
   - Enable the `Launchpad` shortcut clicking on `Show Launchpad`
   - Assign `F10` hotkey.

**That is it!**

Credit to [**Jesse Riddle**](https://medium.com/macoclock/how-in-the-bleep-do-i-mute-my-mic-anywhere-on-macos-d2fa1185b13), [**@viktorklang**](https://gist.github.com/viktorklang/9140756) and **@profzei**