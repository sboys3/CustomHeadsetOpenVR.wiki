# Packed Foveation

Packed foveation is a custom foveation format that packs a high resolution foveated image into the buffer between the game and SteamVR. This allows the center of your vision to reach a higher sharpness than the overall buffer, at the slight cost of peripheral image quality. Due to how standard rendering works, the lower FOV of the foveated region makes it significantly easier to render at a given sharpness than the full FOV of a headset.

## Important Notes

- **Not Standard Foveation**: Packed foveation only works with applications that specifically support packed foveation. If what you are using does not specifically specify **packed foveation**, you should not have this enabled. Enabling it will break the image in all other applications. VRChat is currently the only supported client (see [VRChat](#vrchat)).
- **Disable When Not in Use**: Make sure to disable packed foveation after you are finished using it.
- **Standard Foveation Alternative**: If you are looking for standard foveation, install the Quad Views Foveated OpenXR layer or enable foveation in the application you are using, and leave packed foveation disabled.
- **Settings Location**: All packed foveation settings are found in the **General** tab of the Custom Headset GUI under the **Custom Shader** section

## How Packed Foveation Works

As the name implies, it is a version of foveation that packs the image into the frame buffer.

### A Form of Quad Views

In VR, each eye requires its own image, so a standard frame consists of two views. Foveated rendering splits each eye's image into a high resolution center and a low resolution periphery, giving four views in total - a high resolution foveated view and a low resolution background view for each eye. This approach is known as quad views, and packed foveation is a form of quad views. However, *quad views* here does not refer to OpenXR quad views, but to the general foveation method.

Unlike some other implementations that composite the low resolution periphery and the high resolution foveated region into one extremely large combined frame buffer, packed foveation keeps everything in a much smaller frame buffer. The views are packed together into this single smaller buffer, which is then unpacked while the driver is computing the display distortion. This saves VRAM by using smaller frame buffers, while allowing extreme sharpness to reach the display.

The packed format can also be output directly by games using either OpenVR or OpenXR if implemented in the game. The hurdles to modding packed foveation into a game are significantly smaller because it can be done without significant modification to the game's output pipeline, unlike what Quad Views for OpenXR requires.

### The Packed Frame

When an application has packed foveation enabled, it renders the scene as follows:

- A **high resolution foveated region** - the part of the scene you are looking at - is rendered at high resolution with a dedicated foveation camera. The foveated region takes up a disproportionately large amount of the output buffer so that it can remain high resolution.
- The **rest of the scene** (the background) is rendered at lower resolution and sliced into a grid of square cells. The cells are packed in around the fovea region.
- **Eye tracking data** - where the fovea is located and what is needed to reconstruct the image - is packed into the scene texture by the application.

The fovea and the grid cells are packed into a single buffer. When the driver distorts the image for display, it reads back the packed data and reconstructs the full frame: the high resolution region is placed exactly where it was rendered from, and the periphery is filled in from the grid cells. Because the high resolution region is a dedicated area of the buffer rather than being limited to its on-screen size, the fovea can have a significantly higher sharpness than the headset's overall buffer. For example, the center of your vision can be rendered at near native display resolution while using a smaller overall buffer size, keeping text and faces sharp at a lower overall rendering and VRAM cost.

### Example: Normal Scene vs Packed Scene

The two images below show an example scene before and after packing. On the left is the scene as it is normally rendered. On the right is the same scene packed into a packed foveation buffer. The high resolution foveated region is located at the center of the buffer, and the rest of the scene is tiled around it as a grid of low resolution cells.  
In this case, the main camera is completely reused for packing into the background, and then an additional camera renders the foveated region. This means the background and the final packed image have the exact same resolution. Downsampling the image into the background cells causes only a minor decrease in image quality and does not induce extra aliasing because all source pixels are sampled into the final image when downscaling. Despite how it looks, the background cells still cover 64% of the packed image in this case using the default parameters.

<table>
	<thead>
		<tr>
			<th width="50%">Normal Scene</th>
			<th width="50%">Packed Scene</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><img src="Files/Packed-Foveation/Example-Scene-Normal.png" width="512"></td>
			<td><img src="Files/Packed-Foveation/Example-Scene-Packed.png" width="512"></td>
		</tr>
	</tbody>
</table>

---

## Sharpness and Performance

Generally, I developed packed foveation to increase sharpness instead of increasing performance. However, if you are heavily GPU limited or trying to push more sharpness than your GPU can reasonably do, it does have a decent performance increase. By its nature, QuadViews involves more CPU overhead of rendering multiple cameras, so if you're CPU limited, it will likely hurt performance. However, it allows for significantly more sharpness for a given amount of GPU compute. In many cases it allows for sharpness far more than otherwise possible through brute forcing rendering. So, in general, it multiplies the sharpness that your GPU can do at a slight CPU performance decrease.

### Dream Air Sharpness

Due to the hexagonal subpixel arrangement of the Dream Air, when using the custom shader to sample the subpixels individually, it can do much higher than what the PPD and resolution would initially suggest. Due to that, the Dream Air can show detail in images of up to somewhere around 15000x13000. However, that is near impossible to render on current GPUs. And depending on what methods the game uses for rendering, it may be completely impossible because it will run into DirectX texture size limits. Even if you could render that, or rendered it with foveation in an unpacked buffer, the frame buffers would take up somewhere around 3GB of VRAM alone. Many implementations like the Quad Views Foveated OpenXR layer do this, and any games that have native foveation without OpenXR quad views requirements also have this problem.

Instead with packed foveation, you can run the frame buffers at a modest 150% (5000x4000) resolution. With that, you can reasonably fit a 3000x3000 foveated region into the packed buffer. When a foveated region of 3000x3000 covers 25 degrees of FOV, it reaches a sharpness equivalent to around 15000x13000. This means you can see the full resolution and sharpness of the panel with modest amounts of rendering compute. Getting this full sharpness was one of the major driving factors for developing packed foveation, as it was not possible in other ways.

---

## VRChat

VRChat is currently the only client with packed foveation support. It is implemented through an avatar-based system. The packed foveation image is created entirely on the avatar, which SteamVR can then revert to an extremely sharp image in the custom shader. The avatar simply outputs the packed format as its normal image, so no modification of the VRChat client itself is involved.

### How It Works in VRChat

When the avatar's foveation system is active, the scene is rendered differently:

- Dynamic foveation cameras are placed on top of the avatar's eyes. These are small high resolution cameras that follow your gaze and render the scene in front of the eyes at high resolution, one image per eye.
- The main camera continues to render the scene normally from your viewpoint.
- A compositor shader in the avatar captures the scene rendered by the main camera with a GrabPass and composites it together with the foveation cameras' images: the high resolution foveated images are placed in the fovea regions, the captured background is tiled around them as a grid of cells, and the relative orientation between the foveation cameras and the main camera is packed into the frame as the eye data.

The composite result replaces the image that VRChat submits to SteamVR for each eye. With packed foveation enabled in the custom shader, the driver reads the packed data, reconstructs the full image with the high resolution regions placed where you are looking, and distorts it for the display. It also works decently for fixed foveation when eye tracking is not available.

The setup currently works with VRCFT for dynamic foveation, despite my gripes with that wretched software. Fixed foveation also works reasonably well when you do not input eye tracking data.

### Requirements / Caveats

Because the data for rotation is also stored within the frame, and the locations are packed in a nonlinear fashion, there are a number of restrictions and things that you must do in order to get it functional. Post-processing especially tends to break things. Due to it being entirely implemented on the avatar without any engine integration, there are a large number of caveats.

* **The foveation system must be installed on an avatar**: This is not universal. It requires a system on the avatar to generate the packed foveation image.
* **Disable bloom post processing**: There is a slider to decrease bloom to zero in the accessibility settings of VRChat. Bloom will bleed between the different cells, creating weird artifacts, and in the worst case, completely blow out the data, breaking the foveation.
* **Disable chromatic aberration post-processing**: In many cases, world creators have a global post processing toggle that this is under. Few who implement this wretched post processing defect will put it under its own slider. Chromatic aberration instantly destroys the rotation data and breaks foveation. <br><sub>Personal opinion: Chromatic aberration should never be used in VR. I spend a whole bunch of time perfecting the chromatic aberration profile just for some thick headed idiot to ruin it in a post processing shader. Chromatic aberration is not artistic intent in VR, it is a visual defect. If you know anyone who's enabled it in their world, tell them to turn that garbage off.</sub>
* **Disable vignetting post-processing**: In many cases, world creators have a global post processing toggle that this is under. Few who implement this annoying post processing will put it under its own slider. Because the cells are packed out of order, this will cause random brightness variations across the cells, destroying the immersiveness. <br><sub>Personal opinion: Vignetting should not really be used in VR either. It's not quite as obnoxious as chromatic aberration, but I don't want to be playing Glaucoma simulator either.</sub>
* **Disable SteamVR motion smoothing**: Motion smoothing destroys the data and causes data to move between cells, so it is not usable with packed foveation.
* **The hidden area mesh of the headset must be disabled** Because the data is written to the very corner of the screen, the hidden area mesh will cut it out and prevent foveation from working. As of version 1.3.1 of Custom Headset, there is no universal toggle to disable the hidden area mesh on all headsets, however, I intend to add a toggle for this reason. Only headsets fully implemented into Custom Headset have the ability to disable the hidden area mesh. However, I intend to implement this feature later to make this possible. One thing to note is that hidden area meshes require the game to be restarted to enable or disable, so you must have the hidden area mesh disabled before starting the game.
* **Occasionally, the SteamVR render resolution needs to be slightly changed**: Sometimes the SteamVR render resolution causes some values in the shader to not perfectly line up, causing packed foveation to break. Bumping the render resolution slider by a few percent in SteamVR usually fixes this. Occasionally it takes a few tries, but most values work, so it is only a minor annoyance.
* **Set the IK tracking to lock head**: The eye positions are based on the avatar's head position, so the head needs to be as accurate as possible. Lock both may also work.
* **A full body tracker should be turned on**: Having a full body tracker enabled, even if it is not calibrated, prevents IK movement. Whenever the avatar makes a step, the head position will slightly reposition, which causes temporary offsets whenever moving your head. Having a full body tracker on prevents this movement and makes the foveated region line up better more of the time.
* **Lateral movement of your head causes slight offsets**: Although having a full body tracker decreases some of the more jarring offsets, there will still be some slight offsets whenever you move the position of your head. However, higher frame rates and farther away objects make it less noticeable. Moving with the joystick does not create any offsets and works fine. Head rotation is perfectly compensated for by reprojection, and there are no rotational offsets.
* **Some worlds are completely incompatible with foveation**: Some worlds completely break the foveation and have no toggle to turn post processing off. In that case, you must just disable packed foveation. Occasionally, you can adjust the data scale on the avatar or foveation threshold in the driver to get it working.
* **In-world UI elements like nameplates and personal mirrors are only visible in the foveated region**: You must directly look at such things for them to appear. They cannot be shown in the periphery due to limits of VRChat.
* **Packed foveation automatically disables when looking at the menu**: It is not possible to foveate the menu. So, whenever it is directly in front of your face, packed foveation will completely disable itself.
* **You cannot cover the bottom left corner of your screen**: If something like the menu or a UI element covers the bottom left corner, packed foveation will break because that is where the rotation data is stored.
* **When packed foveation fails, there tends to be flickering among other discomforting effects. If you are photosensitive, you should likely not use this system.** 

### Setup
* Use an avatar with Packed Foveation on it. Currently, this is just my main avatar and you can find it at [here](https://sboys3.com/h/avatar-link.html) if yoou want to test it. I will release the system to the public at some point once it is finished.
Packed foveation can then be enabled in the expression menu at: Toggles 3 > Foveation > Enable
* Enable the Packed Foveation toggle in Custom Headset. You will want to make sure to disable this when you are finished, as it has some performance impact and will occasionally cause flickers.
* Disable Bloom in the VRChat accessibility settings. Disable SteamVR motion smoothing. Disable any post-processing in the world if necessary. Once you disable the conflicting things, the image should look somewhat correct. Review the [requirements](#requirements--caveats) section if any problems occur. Generally, when something breaks packed foveation, you will see the intermediate image, like shown above in the example. You'll then have to try various things in the requirements to get it working.
* Set IK in the VR chat small menu to either lock head or lock both. Using lock hip will offset the foveation and will not be functional. Having a full body tracker connected will disable certain IK head movements and help the foveation to align better.
* Dial in the IPD setting in the avatar expression menu, find some well textured surface, and then fine tune it until the depth of the foveated region perfectly lines up with the surroundings.  
This is a set of steps to follow to line up the IPD setting:  
	* Set the transition width in the custom shader GUI to 0.
	* Disable dynamic in the avatar menu so that you can focus on the top of the foveation region.
	* Look at the top of the foveation region against something where you can clearly see that the top boundary does not line up horizontally.
	* Open up the radial menu for the IPD to fix the depth on the avatar expression menu.
	* Move your hand off to the side so that the foveation turns back on, which will be indicated by the menu shifting around. When the radio menu is in the middle of your view, foveation will be disabled and you will not be able to calibrate it.
	* Rotate the radial menu for the IPD value until the top of the foveation region perfectly lines up with the background. If you have followed all the setup steps before this, when you find the correct value, the foveated region should become seamless.
	* Once you have it dialed in, reset the transition width to 20 and enable Dynamic.
* Set up VRCFT and any of the inputs into it to get eye tracking.


---

## Settings

### Enable Packed Foveation

**Toggle**: Enable packed foveation (default: off)

Enables packed foveation, which packs a high resolution foveated image into the buffer between the game and SteamVR. This is a custom non-standard foveation format. This requires the application to pack eye tracking data into the scene texture.

### Disable for Invalid Data

**Toggle**: Disable packed foveation on the SteamVR side if the packed data is invalid (default: on)

When enabled, packed foveation is disabled on the SteamVR side if the packed data is invalid. This will occasionally result in flickers and should not be used as a substitute for turning off packed foveation when it is not in use.

### Fovea Transition Width

**Range**: 0-100 (default: 20)

What percent of the foveated region is blended with the background to create a smooth transition for packed foveation. Higher values produce a softer edge at the cost of a larger blended area with a slight performance cost. 0 disables the transition and results in a hard edge.

---

## Advanced Packed Foveation Settings

### Packed Foveation Data Threshold

**Range**: 0.0-1.0 (default: 0.5)

This can be varied to combat effects that post processing has on the data. It is the threshold for determining if a packed data channel is a 1 or 0.

The settings below this one describe how the application packs the image. They must exactly match the packed foveation configuration used by the application. If they do not match, the image will be severely distorted. Generally, you should not modify these values unless you also know a way to modify the values in the application that renders the foveation.

### Centered Fovea

**Toggle**: Whether the foveated region is located at the center of the buffer (default: on)

If the foveated region is located at the center of the buffer. Centering the foveation results in better compatibility with the VRC UI.

### Packed Foveation FOV X

**Range**: 1-90 degrees (default: 25)

Horizontal field of view of the foveation camera in degrees. This controls how much of the scene is visible in the foveated region.

### Packed Foveation FOV Y

**Range**: 1-90 degrees (default: 25)

Vertical field of view of the foveation camera in degrees. This controls how much of the scene is visible in the foveated region.

### Packed Foveation Center Size X

**Range**: 0.0-1.0 (default: 0.6)

X size of the foveation center region (0-1). This controls the horizontal size of the high-resolution foveated region. Larger values allow for a higher resolution foveated region when using smaller overall buffer sizes at the expense of the peripheral quality.

### Packed Foveation Center Size Y

**Range**: 0.0-1.0 (default: 0.6)

Y size of the foveation center region (0-1). This controls the vertical size of the high-resolution foveated region. Larger values allow for a higher resolution foveated region when using smaller overall buffer sizes at the expense of the peripheral quality.

### Packed Foveation Grid Count

**Range**: 2-16 (default: 8)

Side length of the background grid. The image is sliced into this many cells per side, so 8 gives an 8x8 grid of 64 cells. More cells spread the background resolution over more independently packed squares.

### Packed Foveation Cell Padding

**Range**: 1.0-1.2 (default: 1.03)

How much each packed cell is padded by when the application packs the image. This prevents the output from reading information from surrounding cells on the boundaries.

### Packed Foveation Fovea Padding

**Range**: 1.0-1.2 (default: 1.01)

How much the fovea region is padded by when the application packs the image. This prevents the fovea region from reading information from surrounding cells on the boundaries.
