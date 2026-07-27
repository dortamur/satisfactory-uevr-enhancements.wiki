This is a mod for Satisfactory intended to accompany Praydog's [Unreal Engine Virtual Reality Tool](https://uevr.io/), to provide VR-specific UI and interaction enhancements, to make playing Satisfactory in VR more practical and enjoyable.

*This mod does not enable VR! It adds VR controls and interactions. You will need [version nightly 1133 or newer](https://github.com/praydog/UEVR-nightly/releases) of the [Unreal Engine Virtual Reality Tool](https://uevr.io/) as well, which runs separately to Satisfactory. You will also need the [Satisfactory 1.2 Fix](https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/UEVR-Satisfactory-fix.zip) for UEVR, and the UEVR Profile to accompany this mod.*

See the [Controls](Controls.md) for tips on buttons, stick and gestures for using VR controllers.

## First Time Installation and Setup

[UEVR Easy Injector](https://uevrdeluxe.org/) has now been updated to support the custom Satisfactory UEVR, so it should make installation of all the dependencies easier!

**Setup Instructions for 1.2.0 using UEVR Easy Injector:**
- Download and install the [Satisfactory Mod Manager](https://ficsit.app/) app
- Go to the [UEVR Enhancements mod page](https://ficsit.app/mod/UEVREnhancements) and select "**↓ Install**" latest version from the right of the page. This should open Satisfactory Mod Manager, install this mod, along with its dependencies.
- Download and install the latest [UEVR Easy Injector](https://uevrdeluxe.org/) (version 3.3.0 or newer)
- Run UEVR Easy Injector and select "Update UEVR Backends" from the home screen and update the "Dortamur" back-end (or just pick "All")
- Select "Satisfactory" from the games list, select "Search profile online", and select either the Steam or Epic version as appropriate and Install it

**Setup Instructions for 1.2.0 manual UEVR Tools setup:**
- Download and install the [Satisfactory Mod Manager](https://ficsit.app/) app
- Go to the [UEVR Enhancements mod page](https://ficsit.app/mod/UEVREnhancements) and select "**↓ Install**" latest version from the right of the page. This should open Satisfactory Mod Manager, install this mod, along with its dependencies.
- Download [nightly 1133 or newer](https://github.com/praydog/UEVR-nightly/releases) of the Unreal Engine Virtual Reality (UEVR) Tool - this is _required_ and the mod will not work without it!
- Unzip it to a folder somewhere, and create a shortcut to `UEVRInjector.exe`
- Download the [Satisfactory 1.2 Fix for UEVR](https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/UEVR-Satisfactory-fix.zip). Open it and copy the three files to the directory you installed UEVR, overwriting the existing files.
- Download the Satisfactory profile for UEVR depending on where you bought Satisfactory:
	- [UEVR Profile for Steam Satisfactory](https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/FactoryGameSteam-Win64-Shipping.zip)
	- [UEVR Profile for Epic Store Satisfactory](https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/FactoryGameEGS-Win64-Shipping.zip).
- Run `UEVRInjector.exe` and select "Import Config". Select the file `FactoryGameSteam-Win64-Shipping.zip` or `FactoryGameEGS-Win64-Shipping.zip` file downloaded in the previous step.<br/>**The filename must be exactly  `FactoryGameSteam-Win64-Shipping.zip` or `FactoryGameEGS-Win64-Shipping.zip` otherwise UEVR will not use the right one on injection!**<br />On import UEVR will open a Windows folder showing you the imported files. This window can be closed.
- Check the [[Troubleshooting]] page if you're having problems with the setup, and for other recommended settings for UEVR and Satisfactory
- Now you're ready to go!

## Starting Satisfactory VR

- Run Satisfactory, and load into your saved game (or start a new game). You should see "Ready for UEVR Injection..." up the top-left if the mod is installed correctly.
- Make sure your VR headset is connected and ready
- For UEVR Easy Injector:
  - Select "Satisfactory" and select "Inject into running game"!
- For the UEVR Tools:
  - Select `FactoryGameSteam-Win64-Shipping` or `FactoryGameEGS-Win64-Shipping` from the Inject menu, and inject into the game
- The first time you start in VR mode after each mod update, a popup will appear after a few seconds and tell you whether you are running the right UEVR and Profile version.
- Note: You can Inject while still in the main menu, but if you have issues with games crashing on loading, it is recommended to inject after loading your save game.

## Performance and Setup Tips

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
- Drop your VR render resolution down
- Use DLSS and set it to "Performance" (for NVIDIA cards)
- Check you're using the right one out of OpenVR/OpenXR
- Start with "medium" graphics settings in-game
...let me know what works best for your setup!

## Upgrading

If you already have the "UEVR Enhancements" mod installed, loading the Satisfactory Mod Manager app should give an option to upgrade to the latest version.
Alternatively, you can download a [release zip from github](https://github.com/dortamur/satisfactory-uevr-enhancements/releases) and unzip it to your Satisfactory `/FactoryGame/Mods/` folder, replacing the existing `UEVREnhancements` mod directory.

If this is your first upgrade for Satisfactory 1.2 or newer make sure you are running version [nightly 1133 or newer](https://github.com/praydog/UEVR-nightly/releases) of UEVR Tools.

Since Satisfactory 1.2, you will also need to download and install the [Satisfactory 1.2 Fix for UEVR](https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/UEVR-Satisfactory-fix.zip). To install, open the downloaded zip file and copy the three files to the directory you installed UEVR, overwriting the existing files.

If a mod update says there is also an update to the UEVR Profile, or you are prompted in-game by the mod, make sure to download and import the latest Satisfactory profile for UEVR, as it may have config adjustments to suit changes to the mod.

It is recommended to reset your old UEVR profile before importing an updated profile. For a full clean UEVR Profile:
- Download the latest Satisfactory profile for UEVR:
	- [UEVR Profile for Steam Satisfactory](https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/FactoryGameSteam-Win64-Shipping.zip)
	- [UEVR Profile for Epic Store Satisfactory](https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/FactoryGameEGS-Win64-Shipping.zip)
- Open the UEVR Tools menu after injecting into Satisfactory by pressing in both controller sticks simultaneously.
- Select "Reset to Default Settings" at the top-left.
- Close Satisfactory, and in the main UEVR Tools control panel, select "Import Config", and then select the `FactoryGameSteam-Win64-Shipping` or `FactoryGameEGS-Win64-Shipping` file you downloaded.<br/>**The filename must be exactly  `FactoryGameSteam-Win64-Shipping.zip` or `FactoryGameEGS-Win64-Shipping.zip` otherwise UEVR will not use the right one on injection!**
Now you should be all set with a clean install of the latest profile!
