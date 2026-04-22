# MeganeX superlight 8K

The Custom Headset driver allows the MeganeX to be run as a native StreamVR headset. This means there are no extra layers between SteamVR and the headset. 

## Shiftall Software
When Custom Headset is running the MeganeX, the Shiftall software has no part in running SteamVR but is still used to change brightness and IPD. The Shiftall software also monitors the headset so it is suggested to leave it running.

Eventually Shiftall will include a version of Custom Headset in their software. When you see the MeganeXsuperlight8K_Native driver that is a version of CustomHeadsetOpenVR. You can continue to use Custom Headset from this repository for newer features and more customization over the built in version.

## MeganeX Settings
All settings have descriptions in the GUI that should give you an idea about what they do.

## Custom Shader

The Custom Headset driver includes a powerful custom shader system that provides significant visual improvements for the MeganeX. For detailed documentation on all shader features, configuration options, and technical implementation details, please refer to the [Custom Shader Documentation](Custom-Shader-Documentation.md).

### Quick Summary

The custom shader is **disabled by default** because it has the potential to break with future versions of SteamVR. When enabled, it provides:

- **Subpixel Shift**: Dramatically improves sharpness (up to 500%) by sampling each subpixel at its correct physical position on the hexagonal display layout
- **sRGB Color Correction**: Corrects oversaturated colors by mapping sRGB content to the appropriate portion of the DCI-P3 color gamut
- **Additional Features**: Contrast adjustment, saturation control, gamma correction, multiple sampling filters, lens color correction, and more

See [Custom-Shader-Documentation.md](Custom-Shader-Documentation.md) for complete feature documentation.