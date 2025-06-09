## Overview

The left controller is focussed on movement, and most movement controls are handled by this controller.

The right controller is focussed on interactions, including weapon aiming & firing, build aiming and adjustments (including nudging), and menu selection.

The controller face buttons are configured as short-cuts for actions also available in the wrist panels.

## Wrist Panel Controls

Each controller has a wrist panel with information and additional actions. Rotate your wrist (like looking at a watch) to see the wrist panels.
Most actions are selectable from these menus without requiring additional face buttons. 

The right wrist has a menu of selectable options, and also shows build information. It changes based on the current build state.
This can be interacted with a number of different ways:
- Point at it with the left controller, and push left trigger to select an option
- Press Up on the right controller stick, roll the stick left or right to highlight an option, and push right trigger to select

The left wrist has a number of tabbed panels with status information, equipment, build quick bar, and scanner.

## Default Satisfactory UI

Due to how the UEVR Injector works, the default UI screens will move about as the right controller moves. 
To interact with these screens, keep the right controller facing forward, and use the left controller as an emulated mouse to interact with the screen.
Note: The current implementation is not a complete mouse replacement, and sometimes not reliable, although most mouse-like actions such as clicking buttons and drag and drop *should* work.

## Gestures

There are some gesture-based actions as alternatives to selecting options from the wrist panel controls:

|                                      |                                                       |                   |
| ------------------------------------ | ----------------------------------------------------- | ----------------- |
| Swing/thrust Melee weapon            |                                                       | Attack!           |
| Swing both hands back and forth while walking      |                                         | Sprint!           |
| Left controller to left side of head | ![press](images/controller-buttons/trigger-left.png)  | Toggle Flashlight |
|                                      | ![press](images/controller-buttons/grip-left.png)     | Toggle HUD        |
| Right controller over right shoulder | ![press](images/controller-buttons/trigger-right.png) | Holster equipment |
|                                      | ![press](images/controller-buttons/grip-right.png)    | Open inventory    |
| Hold food to your mouth              |                                                       | Eat it!           |

## Default Controls

These controls are the defaults, and are used when not in a different mode (building, driving, hypertube, etc...). In other modes, if there is no change to a control, these defaults may still apply. eg; you can move while building.

|                                      |                                                                           |                               |
| ------------------------------------ | ------------------------------------------------------------------------- | ----------------------------- |
| Left Stick                           | ![up/down](images/controller-buttons/joystick-left-2d-vertical.png)       | Move forward/backward         |
|                                      | ![left/right](images/controller-buttons/joystick-left-2d-horizontal.png)  | Strafe left/right             |
| Left Stick Click                     | ![click](images/controller-buttons/joystick-left-pressed.png)             | Toggle sprint (while moving)  |
|                                      | ![click](images/controller-buttons/joystick-left-pressed.png)             | Ping (while still)            |
| Left Trigger                         | ![press](images/controller-buttons/trigger-left.png)                      | Jump/Up                       |
| Left Grip                            | ![press](images/controller-buttons/grip-left.png)                         | Crouch/Down                   |
| Left Buttons                         | ![X](images/controller-buttons/button-x.png)                              | Dismantle mode                |
|                                      | ![Y](images/controller-buttons/button-y.png)                              | Holster equipment             |
| Right Stick                          | ![left/right](images/controller-buttons/joystick-right-2d-horizontal.png) | Turn left/right               |
|                                      | ![up](images/controller-buttons/joystick-right-2d-up.png)                 | Right wrist menu select       |
|                                      | ![down](images/controller-buttons/joystick-right-2d-down.png)             | Reload/Ammo select            |
| Right Trigger                        | ![press](images/controller-buttons/trigger-right.png)                     | Use equipment                 |
| Right Grip                           | ![press](images/controller-buttons/grip-right.png)                        | Interact                      |
| Right Stick Click                    | ![click](images/controller-buttons/joystick-right-pressed.png)            | Sample building               |
| Right Buttons                        | ![A](images/controller-buttons/button-a.png)                              | Build menu / Secondary fire   |
|                                      | ![B](images/controller-buttons/button-b.png)                              | Cycle through equipment       |
| &nbsp;                               |                                                                           |                               |
| **Right Wrist Menu Stick-Selection** |                                                                           |                               |
| Right Stick Up                       | ![up](images/controller-buttons/joystick-right-2d-up.png)                 | Begin right wrist menu select |
| Right Stick Left/Right               | ![up/left/right](images/controller-buttons/joystick-right-up-side.png)    | Highlight menu item           |
| Right Trigger                        | ![press](images/controller-buttons/trigger-right.png)                     | Select highlighted menu item  |

## Building

These controls are for when you are using the build gun to build, nudge, dismantle or paint.

| Building           |                                                                        |                                                 |
| ------------------ | ---------------------------------------------------------------------- | ----------------------------------------------- |
| Right Trigger      | ![press](images/controller-buttons/trigger-right.png)                  | Build item                                      |
| Right Grip         | ![press](images/controller-buttons/grip-right.png)                     | Cancel build action                             |
| Right Stick Click  | ![click](images/controller-buttons/joystick-right-pressed.png)         | Sample building                                 |
| Right Stick Down   | ![down](images/controller-buttons/joystick-right-2d-down.png)          | Rotate/adjust build item (down then left/right) |
| Right Buttons      | ![A](images/controller-buttons/button-a.png)                           | Cycle build mode                                |
|                    | ![B](images/controller-buttons/button-b.png)                           | Cycle build parts                               |
| Left Buttons       | ![hold X](images/controller-buttons/button-x-pressed.png)              | Snap to grid/machines / granular rotate (hold)  |
|                    | ![Y](images/controller-buttons/button-y.png)                           | Hologram lock                                   |
| &nbsp;             |                                                                        |                                                 |
| **Nudge Mode**     |                                                                        |                                                 |
| Right Stick        | ![up/down/left/right](images/controller-buttons/joystick-right-4d.png) | Nudge build part                                |
| Right Trigger      | ![press](images/controller-buttons/trigger-right.png)                  | Build item                                      |
| Right Grip         | ![press](images/controller-buttons/grip-right.png)                     | Unlock hologram                                 |
| Left Buttons       | ![hold X](images/controller-buttons/button-x-pressed.png)              | Nudge in half m increments (hold)               |
|                    | ![Y](images/controller-buttons/button-y.png)                           | Unlock hologram                                 |
| &nbsp;             |                                                                        |                                                 |
| **Dismantle Mode** |                                                                        |                                                 |
| Right Trigger      | ![hold](images/controller-buttons/trigger-right-pressed.png)           | Dismantle selected item(s) (hold)               |
| Right Grip         | ![press](images/controller-buttons/grip-right.png)                     | Cancel dismantle                                |
| Right Buttons      | ![A](images/controller-buttons/button-a.png)                           | Cycle dismantle mode                            |
| Left Buttons       | ![hold X](images/controller-buttons/button-x.png)                      | Filter                                          |
|                    | ![Y](images/controller-buttons/button-y.png)                           | Multi-select                                    |
| &nbsp;             |                                                                        |                                                 |
| **Paint Mode**     |                                                                        |                                                 |
| Right Trigger      | ![press](images/controller-buttons/trigger-right.png)                  | Paint material/colour/decal                     |
| Right Grip         | ![press](images/controller-buttons/grip-right.png)                     | Cancel paint mode                               |
| Right Buttons      | ![A](images/controller-buttons/button-a.png)                           | Cycle paint mode                                |
|                    | ![B](images/controller-buttons/button-b.png)                           | Cycle paint material/colour/decal               |
| Left Buttons       | ![hold X](images/controller-buttons/button-x.png)                      | Filter                                          |
## Vehicles

These controls apply to most vehicles, including drivable vehicles and trains. 

|                   |                                                                          |                          |
| ----------------- | ------------------------------------------------------------------------ | ------------------------ |
| Left Stick        | ![left/right](images/controller-buttons/joystick-left-2d-horizontal.png) | Steering/Change points   |
| Left Buttons      | ![X](images/controller-buttons/button-x.png)                             | Horn                     |
|                   | ![Y](images/controller-buttons/button-y.png)                             | Headlights               |
| Right Buttons     | ![A](images/controller-buttons/button-a.png)                             | Dock                     |
|                   | ![B](images/controller-buttons/button-b.png)                             | Camera Toggle            |
| Left Trigger      | ![press](images/controller-buttons/trigger-left.png)                     | Brake                    |
| Left Grip         | ![press](images/controller-buttons/grip-left.png)                        | Handbrake                |
| Right Trigger     | ![press](images/controller-buttons/trigger-right.png)                    | Accelerate               |
| Right Grip        | ![press](images/controller-buttons/grip-right.png)                       | Exit Vehicle             |
| Right Stick Click | ![click](images/controller-buttons/joystick-right-pressed.png)           | Driving menu/Trains menu |
| Left Stick Click  | ![click](images/controller-buttons/joystick-left-pressed.png)            | Recenter camera          |

## Default Satisfactory UI

These controls are for interacting with the default Satisfactory "flat-screen" interfaces.

|                       |                                                                   |                                 |
| --------------------- | ----------------------------------------------------------------- | ------------------------------- |
| Left/Right Controller |                                                                   | Emulated mouse aiming           |
| Left Trigger          | ![press](images/controller-buttons/trigger-left.png)              | Select / left controller aim    |
|                       | ![hold](images/controller-buttons/trigger-left-pressed.png)       | Drag stack/lever                |
| Left Grip             | ![press](images/controller-buttons/grip-left.png)                 | Split stack / Codex             |
| Right Trigger         | ![press](images/controller-buttons/trigger-right.png)             | Select / right controller aim   |
|                       | ![hold](images/controller-buttons/trigger-right-pressed.png)      | Drag stack/lever                |
| Right Grip            | ![press](images/controller-buttons/grip-right.png)                | Close UI screen                 |
| Right Stick           | ![hold](images/controller-buttons/joystick-right-2d-vertical.png) | Scroll up/down                  |
| Left Buttons          | ![X](images/controller-buttons/button-x.png)                      | Scroll down                     |
|                       | ![Y](images/controller-buttons/button-y.png)                      | Scroll up                       |
| Right Buttons         | ![A](images/controller-buttons/button-a.png)                      | Move stack / equip / auto-build |
|                       | ![B](images/controller-buttons/button-b.png)                      | Move all                        |


