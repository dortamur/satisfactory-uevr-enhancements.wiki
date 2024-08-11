## Setup Tips

- For most setups, use "OpenXR" in the UEVR Tool before injecting it if it is available for your headset
- **Quest** or similar headset using **Virtual Desktop**: Select "OpenXR" for UEVR *and* set "OpenXR Runtime" to "VDXR" in the Virtual Desktop Streamer config
- **Quest** or **Rift** using **Oculus Link**: Select "OpenXR"
- PC **Steam VR** headset: Select "OpenVR"
- VR is a *performance hog*. If your frame-rate is super-terrible, try:
  - Turn off "Global Illumination"!
  - Drop your VR render resolution down
  - Drop your DLSS down to "Performance" (for NVIDIA cards)
  - Check you're using the right one out of OpenVR/OpenXR
- ...let me know what works best for your setup!

## Troubleshooting FAQs

### Windows Defender/Chrome/other virus scanner thinks UEVR is an evil virus!!1!
The UEVR Tool is a very recent open source tool that injects code into your other apps. Injecting code is what viruses do to do bad things, but in this case UEVR needs to do this to enable VR in games like Satisfactory that don't otherwise support it.
You may need to tell your virus scanner to ignore/trust UEVR so it doesn't panic and hide it away from you.

### Satisfactory says "Ready for UEVR Injection..." but it's not in VR
Did you set up UEVR, and "Inject" it into `FactoryGame-Win64-Shipping`? If so and you're still having problems, check the [UEVR site](https://uevr.io/) or the channels in their Flat2VR discord. Also try using it with other Unreal Engine games.

### Wait - I can use UEVR for other games?
Well, yes - it's the "Unreal Engine Virtual Reality Tool". There's a lot of info about how to best configure it and how well it works for other games on the [Flat2VR Discord](https://flat2vr.com/). But the factory must grow...

### Ok, I'm in VR but the controllers don't work!
If the mod is working (message "Ready for UEVR Injection..." shown before injecting UEVR), but controls aren't working, you most likely didn't import the provided [Satisfactory profile for UEVR](https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/FactoryGame-Win64-Shipping.zip), or have reset the settings.

### The in-game screens move about when I move my right controller!
UEVR does some magic hacks to work, and one of the side-effects is to be able to "aim" with your controller, it tricks the game into thinking the game camera is there - which affects where the screen-space UI ends up. That is - Yes, we know about it, No, we don't have a fix right now.

### So how do I click on stuff if the screen keeps moving?
Hold your right controller still so the screen is in front of you, and then use your *left* controller to point and click at things shown on the screen. Trigger emulates a mouse left-click, and Grip emulates a right-click.

### I still can't click on some stuff!!
Yeeeeaaah, it's not perfect, is sometimes a bit flaky, and some buttons just refuse to be clicked. You can try pressing "A" on the *right* controller, which seems to be some built-in left-click like event that sometimes work when the left trigger doesn't. 🤷‍♂️
You may need to drop back to flat-mode for manual mouse fiddling occasionally (how you do this depends on your headset and how you're connecting).

### I click stuff to change settings, but when I close the screen the settings reset
This can happen when the Satisfactory game window doesn't have focus. Did you Alt-tab to Satisfactory Calculator on another screen? Make sure Satisfactory has the active focus.

### Aieee! Smooth turn makes me want to hurl!
Snap Turn is now supported! Go into the Main Menu, select "Mods" then "UEVR Enhancements", and change the "VR Turning Style" to "Snap Turning".
Adjust the angle of the snap turn using the "Snap Turn Angle" setting. The value here is multiplied by 5, so for a snap-turn of 45 degrees, set this to 9.

### The controller buttons/sticks are doing different things than what is shown under the [[Controls]] page!
Have you tried custom controller bindings before trying the mod? Check the file `%LocalAppData%\FactoryGame\Saved\Config\Windows\GameUserSettings.ini` and make sure there are *no* `mPlayerMappedKeys` entries in there for `Gamepad` keys, as they will clash with the mod control bindings.

### How do I do (snapping, rotate, other...)?
Most actions are available either in the right wrist panel for context actions, or the left wrist panel for information, equipment and quick-building.
Many actions can also be done with the VR controllers - check the [[Controls]] page for how to use buttons, sticks and gestures.

### One eye is black and/or there's lots of flickering!
Are you using Virtual Desktop to connect? If so, make sure you pick OpenXR in the UEVR Tools *and* set the OpenXR Runtime to VDXR in the Virtual Desktop Streamer config.

### I have some other problem!
If you have any other issue not covered here, or want to give some feedback, join the [#sf-support](https://discord.com/channels/747967102895390741/1247514744542335006) channel on Discord and tell us there.
