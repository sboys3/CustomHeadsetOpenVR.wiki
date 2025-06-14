# Hidden Area Meshes

![hero](https://github.com/user-attachments/assets/b0723ab3-fc22-4b80-9e9d-a3602ee3cd74)

The Hidden Area Meshes are used to skip rendering the corners of the displays (since they aren't visible through the lenses anyway).
This can improve the GPU performance in applications that use them, as well as reduce glare.

The meshes are usually applied when a game starts, so you'll need to reboot your game for any setting changes to apply.

## Configuration Guide

### 1. Enable Hidden Area Meshes, Test Mode, and increase all the radius settings to 0.5.

<img src="https://github.com/user-attachments/assets/ee409e69-d975-4fdf-9845-73c48052e963" height="auto" width="600"/>  

Test Mode inverts the hidden area mesh, only showing you the parts of the screen that will be hidden when Test Mode is later disabled.  

The last "Mesh Detail" setting controls how many points are used for each corner.
A higher value will result in smoother edges.

### 2. Start SteamVR Home via the SteamVR Settings, and (optionally) check the "Display VR View" option in SteamVR.

<img src="https://github.com/user-attachments/assets/8fcbf851-93c6-4a4e-9db4-04372a0034b3" width="auto" height="400"/><img src="https://github.com/user-attachments/assets/cca5f51c-c0f1-47e2-825f-48139e206fcd" width="auto" height="200"/>

Your displays will now look like this:

| In Game (text added) | In HMD (note that displays are rotated) |
|:-------:|:------:|
|<img src="https://github.com/user-attachments/assets/b4266745-8e9d-46f6-bc97-dd78ade2d118" width="auto" height="300"/>|<img src="https://github.com/user-attachments/assets/eddcb759-7189-4b03-ab1b-1d871e664044" width="auto" height="300"/>|

### 3. Adjust the settings to your liking.

Restart SteamVR Home by toggling the "SteamVR Home" option in SteamVR Settings to see the hidden area mesh changes.

You may also want to adjust your FoV settings at this point, as the Test Mode gives you a good indication of the horizontal and vertical limits.

Example of modified settings:

<img src="https://github.com/user-attachments/assets/33f485a2-7109-49d3-8f59-6d95604fe6f0" height="300"/>

| In Game | In HMD |
|:-------:|:------:|
|<img src="https://github.com/user-attachments/assets/9b4e5f81-0c95-4238-b8e3-390e26cf8adc" width="auto" height="300"/>|<img src="https://github.com/user-attachments/assets/42b40058-0459-49d5-ad34-9a3fdfa32ad6" width="auto" height="300"/>|

### 4. Once you're happy with how much is cut out, disable Test Mode and restart SteamVR Home again to see the result.

| In Game | In HMD |
|:-------:|:------:|
|<img src="https://github.com/user-attachments/assets/b0723ab3-fc22-4b80-9e9d-a3602ee3cd74" width="auto" height="300"/>  <br />With mesh|<img src="https://github.com/user-attachments/assets/a88cd5d9-93cb-4337-8ac1-c589b0f221f1" width="auto" height="300"/>  <br />With mesh\*|
|<img src="https://github.com/user-attachments/assets/0e187678-b928-4666-b619-21883e9eadce" width="auto" height="300"/>  <br />Without mesh|<img src="https://github.com/user-attachments/assets/ee06674a-711b-4384-a79e-aac72ce4d7f0" width="auto" height="300"/>  <br />Without mesh|

\* The line you see in the bottom and right corners in the HMD view here is a bug in how SteamVR Home applies the mesh.
I have not noticed it in other games.

## Notes and Disclaimers

1. UEVR does not support hidden area meshes.
Games need to explicitly use hidden area meshes and the UEVR mod does not yet have a way to do that (see [this open UEVR issue](https://github.com/praydog/UEVR/issues/203#issuecomment-1958821439)).

2. With a uniform 0.5 radius mesh, the amount of pixels used by the game's pixel shader is theoretically ~21% lower than with no hidden area mesh (area of a square minus the area of circle: 1 - π×0.5² = 0.21).
This can have a notable and positive impact on your frame rate if you are GPU-limited, but the scale of that impact will vary from game to game.

3. The performance impact (if any) from the "Mesh Detail" setting has not been tested.

4. While using Test Mode, you may be able to see a corner lit up in your peripheral vision, but not when looking directly towards it.
This is due to your iris's position relative to the edge limits of the HMD lenses;
When looking left, your iris moves to the left and is able to see further past the right HMD lens edge than when looking right.

5. Only the "Standard" hidden area mesh type is implemented in the driver (this seems to be the one most games use).
There are also "Inverse" and "LineLoop" styles that the compositor itself can use and apply to the distortion mesh (effectively clipping out anything the game might've sent outside of that area).
These compositor mesh styles are not implemented as they were buggy, required full SteamVR compositor reboots to apply, and had a negligible performance impact (the compositor stage that runs after the game has already rendered its output).