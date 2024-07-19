It is recommended to use the provided [Satisfactory profile for UEVR](https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/FactoryGame-Win64-Shipping.zip) alongside the "UEVR Enhancements" mod.

If you want to set up your own profile, these are the recommended settings for best mod compatibility:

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
