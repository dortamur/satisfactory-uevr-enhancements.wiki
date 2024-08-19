This is a rough to-do list of features, ideas, and goals...

# Big Goals

Some big key features that would be nice to accomplish some day... Some of these are expanded in the "Planned" list below...
- Native VR implementation (not relying on UEVR)
- Interactive Gestures
- Full VRIK Body
- Network sync of body gestures/movement (including to flat players)
- Much improved Game UI behaviour (ongoing quest)

# To Do

Features that are planned - or at least under consideration. Things may change, or be cancelled!

- VR Pointer
	- [ ] Pointer context - hide/show based on equipment or aimed at buildable
	- [ ] Multiplayer sync
- Right Hand Menu Context/Info
	- [ ] Indicate when Nudge is not available
	- [ ] Haptics on interaction
- Left Hand Menu Context/Info
	- [ ] Use current equip icon/holster desaturated as Equip tab icon
	- [ ] Move Objectives to LH panel (hide in main GUI)
	- [ ] Add UI for configuring Build hotbars
- Extra Controller Actions
	- [ ] Long-press Build trigger for temporary Nudge mode (although button toggle is pretty good already)
	- [ ] Long-press Equipment toggle to holster/draw
	- [ ] Long-press B: Part/Equipment/Material radial select
- Equipment & Pioneer representation
	- [ ] Split Hover Pack / Hide right-hand / Custom Hover Pack separate controllers
	- [ ] RH Nobelisk attachment - currently in UEVR Profile
	- [ ] Hands
	- [ ] Full VRIK arms/body
- Immersive VR Interactions
	- [ ] VR "swing" Stun-Stick
	- [ ] VR Nobelisk detonation interaction (push plunger)
	- [ ] VR "eat" consumable/inhaler
	- [ ] Boom Box custom interaction controls
	- [ ] Zipline custom interaction (hold above head/player offset)
	- [ ] Over the shoulder Holster
	- [ ] Launch Payload button-mash
	- [ ] Pat Lizard Doggos
	- [ ] Vehicle steering
	- [ ] Vehicle exit
	- [ ] Vehicle horn?
- Interactions with in-game objects/buildings/machines
	- [ ] Fix Shift-Click emulation
	- [ ] "Space" toggle hand build
	- [ ] World-space UI migration
- New HUD specific to VR
	- [ ] Resurrect prototype Initial "HUD" widget
	- [ ] Compass
	- [ ] Health
	- [ ] Equipment status
	- [ ] Danger indicators?
- Vehicle camera/controls adjustments
	- [ ] Cyber Wagon?
	- [ ] Drones?

# Done

Features that are implemented so far...
- General Usability
	- [x] Delay VR "mode" initialisation until after UEVR injection ✅ 2024-03-10
	- [x] Show shortcut controller buttons on related wrist panel buttons ✅ 2024-05-24
	- User settings
		- [x] Smooth Turn ✅ 2024-05-22
		- [x] Snap Turn ✅ 2024-08-17
		- [x] Auto-Sprint ✅ 2024-05-22
- Raycast beam/cursor for Build & Gun equipment
	- [x] Basic Pointer/target dot ✅ 2024-02-18
	- [x] Pointer context - hide/show based on current state ✅ 2024-07-01
- Early Game UI changes:
	- [x] Hide Scanner until usable - nah, you use it really early ✅ 2024-07-02
	- [x] Hide Map until usable ✅ 2024-06-05
- Right Hand Menu Context/Info
	- [x] Switch sub-menus based on State (and sub-states like Nudge mode) ✅ 2024-02-10
	- Dismantle State
		- [x] Show filtered item ✅ 2024-02-11
		- [x] Show Mass Dismantle selected count/total ✅ 2024-02-11
		- [x] Show Dismantle materials refund ✅ 2024-06-03
	- Build State
		- [x] Show name of item being built ✅ 2024-02-10
		- [x] Show length of item being built ✅ 2024-05-12
		- [x] Show materials cost/availability ✅ 2024-06-03
		- [x] Toggle Snap to Guidelines (Ctrl) ✅ 2024-05-18
		- [x] Rotation ✅ 2024-02-18
	- Build+Nudge State
		- [x] Add functional arrows for nudging and committing ✅ 2024-02-11
		- [x] Add left-stick nudging ✅ 2024-03-02
	- Paint State
		- [x] Quick Switch ✅ 2024-02-11
		- [x] Show paint swatch - name only ✅ 2024-05-12
		- [x] Show filtered item ✅ 2024-05-12
	- [x] Menu hide/show based on controller "roll" ✅ 2024-02-24
	- [x] Menu hide/show based on Right-Stick Up menu interaction ✅ 2024-03-03
	- [x] Info mode to show building info when menu closed ✅ 2024-03-22
- Left Hand Menu Context/Info
	- [x] Replicate Equipment & Health HUD ✅ 2024-03-02
	- [x] Hide replicated UI from main UI ✅ 2024-03-03
	- [x] Hide other main UI elements ✅ 2024-03-03
	- [x] Tabbed controls: ✅ 2024-04-26
		- [x] Quick Build hotbar ✅ 2024-04-26
		- [x] Equipment selection ✅ 2024-04-28
		- [x] Resource Scanner ✅ 2024-04-26
	- [x] General Status (alternative to HUD) ✅ 2024-05-11
	- [x] Smart Auto-switch tab based on gameplay actions ✅ 2024-05-26
- Movement/Controls
	- [x] Left Stick forward/back/strafe ✅ 2024-02-11
	- Right Stick
		- [x] Lock vertical/horizontal circular movement mode ✅ 2024-02-17
		- [x] Left/Right smooth turn ✅ 2024-02-17
		- [x] Left/Right snap turn ✅ 2024-08-10
		- [x] Up/circle context actions ✅ 2024-03-02
		- [x] Down/circle context actions (build rotate/pivot) ✅ 2024-02-18
	- Context right-trigger/grip
		- [x] Build Mode ✅ 2024-03-02
		- [x] Dismantle Mode ✅ 2024-02-25
		- [x] Nudge Mode ✅ 2024-03-02
		- [x] Paint Mode ✅ 2024-04-21
		- [x] Equipment ✅ 2024-02-25
		- [x] LH Menu pointer ✅ 2024-04-03
	- Extra Controller Actions
		- [x] Button for Snap ✅ 2024-05-07
		- [x] Button for Dismantle Multi-select (with hold/drag) ✅ 2024-05-07
		- [x] Button for Mode cycle ✅ 2024-05-07
		- [x] Button for Hologram lock ✅ 2024-05-07
	- [x] Vehicles basic driving support ✅ 2024-05-25
- Equipment & Pioneer representation
	- [x] Attach build gun to RH ✅ 2024-02-24
	- [x] Attach other equipment to RH ✅ 2024-02-25
	- [x] Attach consumable items to RH ✅ 2024-05-03
	- [x] Hide Equipment on wrist menu interaction ✅ 2024-05-11
	- [x] Hide Body and Equipment (mask, hoverpack, bladerunners, etc...) ✅ 2024-07-01
	- [x] LH Nobelisk detonator ✅ 2024-03-06
	- [x] Custom transpose/rotate for select equipment ✅ 2024-02-29
	- [x] Default VR Controller meshes ✅ 2024-04-03
- Larger Palette selections
	- [x] Hotkey/Quick Bar ✅ 2024-03-09
	- [x] Inventory (existing UI/fake mouse) ✅ 2024-04-24
	- [x] Build/Blueprints (existing UI/fake mouse) ✅ 2024-04-21
	- [x] Paint/Materials (existing UI/fake mouse) ✅ 2024-04-21
- Interactions with in-game objects/buildings/machines
	- [x] Basic Interaction (pick berry, gather grass) ✅ 2024-03-08
	- [x] Interact with machine/device - trigger ✅ 2024-03-08
	- [x] Mouse-style interaction with default interaction menu screens ✅ 2024-04-21
	- [x] Stick up/down to scroll UI pane with scrollbar (uses buttons, but works) ✅ 2024-05-08
	- [x] "Close" when "Interact" pressed when already in Menu mode ✅ 2024-04-21
- New HUD specific to VR
	- [x] Initial prototype "HUD" widget ✅ 2024-04-07
	- [x] Health ✅ 2024-04-13
	- [x] Equipment status ✅ 2024-04-13
- Vehicle camera/controls adjustments
	- [x] General vehicle controls/recognition ✅ 2024-07-01
	- [x] Factory Cart ✅ 2024-07-01
	- [x] Explorer ✅ 2024-07-01
	- [x] Tractor ✅ 2024-07-01
	- [x] Truck ✅ 2024-07-01
	- [x] Train ✅ 2024-07-01
	- [x] Hypertubes? ✅ 2024-07-01
- Code Structure Improvements
	- [x] Combine common elements of `VRControllerRight` and `VRControllerLeft` into common class ✅ 2024-06-02
	- [x] Replace Equipment positioning selection spaghetti with transform map ✅ 2024-05-03
	- [x] Refactor VRCoordinator as a System ✅ 2024-08-04
	- [x] Split Equipment handling out from `VRCoordinator` into separate class ✅ 2024-07-12
	- [x] Split Input/Controller handling out from `VRCoordinator` into separate class and refactor ✅ 2024-07-27



