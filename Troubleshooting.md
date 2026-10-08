## Setup Tips

For most setups, use "OpenXR" in the UEVR Tool before injecting it if it is available for your headset
### Quest / Pico
- For best results use **Virtual Desktop**:
	- Get Virtual Desktop for your headset: [Quest](https://www.meta.com/experiences/2017050365004772/), [Pico](https://store-global.picoxr.com/global/detail/1/3540), [Viveport](https://www.viveport.com/apps/057d9b7a-02eb-4f98-8b1e-13e92680f3df)
	- Download the [**Virtual Desktop Streamer**](https://www.vrdesktop.net/) app and set "OpenXR Runtime" to "VDXR" in the Streamer config
	- Select "OpenXR" for UEVR Tools
- When using **Oculus Link**: Select "OpenXR" - but "OpenVR" works ok
- When using **Steam Link**: Select "OpenVR" - do *not* use "OpenXR" as it is busted.
- Of the two free options Oculus Link and OpenXR are better performance than Steam Link.
### Index / PC SteamVR
- Select "OpenVR" for UEVR Tools
### Performance
VR is a *performance hog*. If your frame-rate is super-terrible, try:
- Turn off "Global Illumination"!
- Start with "medium" graphics settings in-game
- Drop your VR render resolution down
- Use DLSS and set it to "Performance" (for NVIDIA cards)
- Check you're using the right one out of OpenVR/OpenXR
...let me know what works best for your setup!

## Known Issues

There are a few issues that have not yet been resolved in the mod. These currently include:
- Pioneer Customisation UI is still trippy, but is now useable
- Nobelisk throw is more of a dribble
- Reviving a Pioneer does not work
- Mouse emulation doesn't work if the game does not have focus

## Troubleshooting Mod Setup

If the mod is not working, please follow these steps to verify you have correctly installed and set up both the UEVR Enhancements mod and the required UEVR tool and profile.
- [ ] Check that SML is installed by running Satisfactory and verifying on the Main Menu that the Mod Loader is listed below the game version on the bottom left of the screen:
  <br/><img src="images/troubleshoot-sml-version.png" /><br/>
   If this is not shown, download the latest [Satisfactory Mod Manager](https://ficsit.app/), install it, enable mods, and search for and install the "UEVR Enhancements" mod
- [ ] Check that the "UEVR Enhancements" mod is installed by running Satisfactory and selecting "Mods" from the main menu. Verify that "UEVR Enhancements" is listed. Select it to access mod options.
  <br/><img src="images/troubleshoot-mod-loaded.png" /><br/>
- [ ] Check that UEVR Tools has the new UEVR Profile installed for Satisfactory and the UEVR Enhancements mod.
	- Run UEVR Tools and select "Open Global Directory".
	- Verify that there is a folder called `FactoryGameSteam-Win64-Shipping` if you use the Steam version of Satisfactory or `FactoryGameEGS-Win64-Shipping` if you use the Epic Store version of Satisfactory
	- Open the `FactoryGameSteam-Win64-Shipping`/`FactoryGameEGS-Win64-Shipping` folder, and open the `scripts` folder. Check that it contains the file `UEVREnhancements.lua`
  <br/><img src="images/troubleshoot-uevr-script-installed.png"/><br/>
  If any of the above steps are not correct, then the UEVR Profile has not been installed properly. Check the [Getting Started](Getting-Started) page and follow the instructions to download and import the correct profile into UEVR. *Make sure the zip file name of the profile is correct and does not have any trailing characters!*
- [ ] Load a Satisfactory Save Game and verify that the "Ready for UEVR injection..." message is shown at the top-left (note: this may not show if you have disabled it in the mod settings)
  <br/><img src="images/troubleshoot-ready-for-injection.png"/><br/>
- [ ] Switch to the UEVR Tool and Inject into  `FactoryGameSteam-Win64-Shipping`/`FactoryGameEGS-Win64-Shipping`. Click both left and right sticks in at the same time to open the UEVR configuration. Check that:
	- The UEVR version is version nightly 1140 or newer
	- The menu includes a "LuaLoader" section
	- The Lua config shows "UEVREnhancements.lua" as a Known Script that is enabled
  <br/><img src="images/troubleshoot-uevr-script-loading.png"/><br/>
  If this is not the case, redownload and install UEVR [nightly 1140 or newer](https://github.com/praydog/UEVR-nightly/releases), and import the UEVR profile as detailed on the [Getting Started](Getting-Started) page

If you have any other issues, continue on to the next section...

## Troubleshooting Other Issues FAQs

### Windows Defender/Chrome/other virus scanner thinks UEVR is an evil virus!!1!
The UEVR Tool is a very recent open source tool that injects code into your other apps. Injecting code is what viruses do to do bad things, but in this case UEVR needs to do this to enable VR in games like Satisfactory that don't otherwise support it.
You may need to tell your virus scanner to ignore/trust UEVR so it doesn't panic and hide it away from you.

### The game keeps crashing/freezing!
This could be a number of things - here's some things to check:
- If you have "Hardware-accelerated GPU scheduling" enabled, try turning it off as it can cause problems with UEVR. This setting is under Windows System -> Display -> Graphics -> Advanced graphics settings.
- If XR_APILAYER_MBUCCHIA_toolkit mentioned in the error dump, you're using OpenXR Toolkit, which causes this crash due to compatibility issues. Disable OpenXR Toolkit for Satisfactory.
- If crashes on UEVR inject and you're using a Windows MR headset, try setting `r.ShadowQuality 0` on the console (press `~` to access) before injecting. If this works, you can add this to `%LocalAppData%\FactoryGame\Saved\Config\Windows\engine.ini` under a `[SystemSettings]` heading
- If you're using Vulkan rendering, try using DirectX12 or DirectX11 instead

### I'm getting a double-render problem with things appearing twice
If you are seeing double of your hands, equipment, HUD and UI (things that are close to you), then you may not be running a new enough version of Praydog's UEVR (the [Satisfactory 1.2 Fix for UEVR](https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/UEVR-Satisfactory-fix.zip) also still works).
A similar issue can also be caused by older pre-RTX graphics card, such as a NVIDIA 1080? If so, try launching with the Direct X11 mode.

### One eye is black and/or there's lots of flickering!
Are you using Virtual Desktop to connect? If so, make sure you pick OpenXR in the UEVR Tools *and* set the OpenXR Runtime to VDXR in the Virtual Desktop Streamer config.

### Satisfactory says "Ready for UEVR Injection..." but it's not in VR
Did you set up UEVR, and "Inject" it into `FactoryGame*-Win64-Shipping`? If so and you're still having problems, check the [UEVR site](https://uevr.io/) or the channels in their Flat2VR discord. Also try using it with other Unreal Engine games.

### Wait - I can use UEVR for other games?
Well, yes - it's the "Unreal Engine Virtual Reality Tool". There's a lot of info about how to best configure it and how well it works for other games on the [Flat2VR Discord](https://flat2vr.com/). But the factory must grow...

### Ok, I'm in VR but the controllers don't work!
If the mod is working (message "Ready for UEVR Injection..." shown before injecting UEVR), but controls aren't working, check that:
- You are using [nightly 1140 or newer](https://github.com/praydog/UEVR-nightly/releases) of UEVR
- You imported the correct Satisfactory profile for UEVR, and have not reset the settings

### The controllers move my hands in VR, but none of the buttons work!
If you have another game controller plugged in or controller emulator software, try unplugging/disabling it, as UEVR may be picking up the wrong controller's button events.<br/>
*Update: This should now be resolved, and it will use the first controller you press a button on if you have multiple controllers connected*

### The in-game screens move about when I move my right controller!
This should no longer be an issue now - it's fixed! If you are still seeing this, check you have the correct Satisfactory profile for UEVR

### Mouse Pointer doesn't work - or - I can't click on stuff - or - I click stuff to change settings, but when I close the screen the settings reset
This can happen when the Satisfactory game window doesn't have focus. Did you Alt-tab to Satisfactory Calculator on another screen? Make sure Satisfactory has the active focus.

### Aieee! Smooth turn makes me want to hurl!
Snap Turn is supported! Go into the Main Menu, select "Mods" then "UEVR Enhancements", and change the "VR Turning Style" to "Snap Turning".
Adjust the angle of the snap turn using the "Snap Turn Angle" setting. The value here is multiplied by 5, so for a snap-turn of 45 degrees, set this to 9.

### I use Snap Turn and can't rotate buildings!
Make sure you are using the *Mod* "Snap Turn" option, configured in-game under the "Mods" -> "UEVR Enhancements" settings. *Do not use UEVR Snap Turn* as it will clash with the mod controls.
In general, do not change UEVR settings - use the Mod options *only*.

### The controller buttons/sticks are doing different things than what is shown under the [[Controls]] page!
Have you tried custom controller bindings before trying the mod? Check the file `%LocalAppData%\FactoryGame\Saved\Config\Windows\GameUserSettings.ini` and make sure there are *no* `mPlayerMappedKeys` entries in there for `Gamepad` keys, as they will clash with the mod control bindings.

### How do I do (snapping, rotate, other...)?
Most actions are available either in the right wrist panel for context actions, or the left wrist panel for information, equipment and quick-building.
Many actions can also be done with the VR controllers - check the [[Controls]] page for how to use buttons, sticks and gestures.

### I can't see the aiming dot in some environments!
The aiming dot target defaults to "Red", albeit a white-hot red. You can change to a different colour through the mod options, which may be more visible for you.

### The game gives a LuaLoader error popup and crashes on UEVR injection!
 If you get a popup with a UEVR lua error along the lines of:
```
sol: runtime error: caught (...) exception
stack traceback:
   [C]: in field 'activate'
```
...edit `%LocalAppData%\FactoryGame\Saved\Config\Windows\engine.ini`  and make sure you do *not* have `gc.MaxObjectsInEditor` and `gc.MaxObjectsInGame` set to a high number (`1000000000` is a popular setting in Satisfactory modding circles). Reduce the number, or remove the setting.
If you don't have this setting in `engine.ini`, back up the file and delete it, so the game creates a new config with default values.

### I have some other problem or want to give feedback!
If you have any other issue not covered here, or want to give some feedback, please join the [Flat2VR Discord](https://flat2vr.com) and tell us there:
- Step #1: Join Flat2VR discord: [https://flat2vr.com/](https://flat2vr.com/ "https://flat2vr.com/")
- Step #2: Join Satisfactory VR channels:    [#sf-join](https://discordapp.com/channels/747967102895390741/1247534737585864745)
- Step #3: Check out the other Satisfactory VR channels, like #sf-general for general chat and feedback, #sf-support if you need some help, etc...
- Step #4: Check out the other UEVR channels, like #ue-support -  if you encounter graphical issues or problems injecting UEVR, this channel will most likely know more than in #sf-support
