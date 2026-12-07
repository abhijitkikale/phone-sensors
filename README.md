# Phone Sensors

A pocket set of 11 tools that use your phone's sensors. Works offline, installs to the home screen,
and keeps everything on the phone: nothing is recorded, saved or sent anywhere.

| Group | Tools |
|---|---|
| Direction & tilt | Compass, Level (flat, edge, slope), Metal finder |
| Motion | Motion meter (g-force, vibration, free fall), Steps |
| Sound | Sound meter, Tuner |
| Location | Speedometer, Location (with "mark this spot" to find your way back) |
| Camera & light | Torch (steady, SOS, strobe), Colour finder |

Every tool starts only when you tap Start, asks permission at that moment, explains what to do if it is
declined, and switches the sensor off when you leave. Every tool also carries a reference table
(for example the decibel scale next to the Sound meter), so a reading always has something to compare with.

## Run it
```powershell
node serve.js 5174     # then open http://localhost:5174
```
Sensors need a secure page (https or localhost), which GitHub Pages provides.

## Browser support, honestly
Android Chrome supports almost everything. iPhone Safari supports motion, orientation, sound, camera
and location, but not the magnetic sensor (Metal finder) or switching the flash (Torch offers a screen
light instead). Web pages cannot count steps or track in the background, so keep the screen on.
These tools have been tested with simulated sensor events, not yet on a real phone.
