This is a work-in-progress mod for Satisfactory intended to accompany Praydog's [Unreal Engine Virtual Reality Tool](https://uevr.io/), to provide VR-specific UI and interaction enhancements, to make playing Satisfactory in VR more practical and enjoyable.

*This mod does not enable VR! It adds VR controls and interactions. You will need the [Unreal Engine Virtual Reality Tool](https://uevr.io/) as well, which runs separately to Satisfactory. You will also need the UEVR Profile to accompany this mod.*

See the [Controls](Controls.md) for tips on buttons, stick and gestures for using VR controllers.

## First Time Installation and Setup

- Download and install the [Satisfactory Mod Manager](https://ficsit.app/) app
- Go to the [UEVR Enhancements mod page](https://ficsit.app/mod/UEVREnhancements) and select "**↓ Install**" latest version from the right of the page. This should open Satisfactory Mod Manager, install this mod, along with its dependencies. 
- Download the UEVR tool from its [releases on github](https://github.com/praydog/UEVR/releases)
- Unzip it to a folder somewhere, and create a shortcut to `UEVRInjector.exe`
- Download this [Satisfactory profile for UEVR](https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/FactoryGame-Win64-Shipping.zip)
- Run `UEVRInjector.exe` and select "Import Config". Select the file `FactoryGame-Win64-Shipping.zip` file downloaded in the previous step
- Check the Setup Tips on the [[Troubleshooting]] page for other recommended settings for UEVR and Satisfactory
- Now you're ready to go!

## Starting Satisfactory with UEVR

- Run Satisfactory, and load into your saved game (or start a new game). You should see "Ready for UEVR Injection..." up the top-left if the mod is installed correctly.
- Make sure your VR headset is connected and ready
- Run the UEVR tool, select `FactoryGame-Win64-Shipping` from the Inject menu, and inject into the game

## Upgrading

If you already have the "UEVR Enhancements" mod installed, loading the Satisfactory Mod Manager app should give an option to upgrade to the latest version.
Alternatively, you can download a [release zip from github](https://github.com/dortamur/satisfactory-uevr-enhancements/releases) and unzip it to your Satisfactory `/Mods/` folder, replacing the existing `UEVREnhancements` mod directory.

If a mod update says there is also an update to the UEVR Profile, or you are prompted in-game by the mod, make sure to download and import the latest [Satisfactory profile for UEVR](https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/FactoryGame-Win64-Shipping.zip), as it may have config adjustments to suit changes to the mod. 

It is recommended to reset your old UEVR profile before importing an updated profile. For a full clean UEVR Profile:
- Download the latest [Satisfactory profile for UEVR](https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/FactoryGame-Win64-Shipping.zip)
- Open the UEVR Tools menu after injecting into Satisfactory by pressing in both controller sticks simultaneously.
- Select "Reset to Default Settings" at the top-left.
- Close Satisfactory, and in the main UEVR Tools control panel, select "Import Config", and then select the `FactoryGame-Win64-Shipping.zip` file you downloaded
Now you should be all set with a clean install of the latest profile!
