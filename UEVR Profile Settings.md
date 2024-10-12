It is required to use the provided Satisfactory profile for UEVR alongside the "UEVR Enhancements" mod, as it now includes a Lua script specific to the mod.
	- [UEVR Profile for Steam Satisfactory](https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/FactoryGameSteam-Win64-Shipping.zip)
	- [UEVR Profile for Epic Store Satisfactory](https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/FactoryGameEGS-Win64-Shipping.zip)

If you want to change settings to tweak your own profile, these are the recommended settings for best mod compatibility:

- Show Advanced Options: enable
- VR
	- Input
		- Aim Method
			- Type: "Right Controller"
			- Multiplayer Support: enable
		- Controller
			- DPad Shifting: disable
		- Roomscale Movement: enable
	- ???
		- Decoupled Pitch: enable

- UObjectHook
	- Main
		- Config
			- Enabled At Startup: enable
		- Common Objects
			- Acknowledged Pawn
				- Components
					- UEVRCameraMount
						- Attach Camera to
						- Save state
				- Properties
					- Children
						- Equip_NobeliskDetonator_C
							- Components
								- SkeletalMeshComponent
									- Attach to right hand
									- Save state
