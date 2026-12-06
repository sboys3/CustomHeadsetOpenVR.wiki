# MeganeX 8K

The Custom Headset driver allows the MeganeX to run as a native SteamVR headset. This means there is no extra layer between SteamVR and the headset.

## Shiftall Software

When Custom Headset is running the MeganeX, the Shiftall software has no part in running SteamVR but is still used to change brightness and IPD. The Shiftall software also monitors the headset so it is suggested to leave it running.

Shiftall now ships a version of Custom Headset with their software (it shows up as the `MeganeXsuperlight8K_Native` driver in SteamVR) and it runs by default with the MK2. You can continue to use Custom Headset from this repository for newer features and more customization over the built in version.

## MeganeX Settings

All settings have descriptions in the GUI that should give you an idea about what they do. The MeganeX 8K page in the GUI covers everything from the distortion profile to advanced options like render resolution multipliers, FOV zoom, and eye rotation.

## Custom Shader

The Custom Headset driver includes a powerful custom shader system that provides significant visual improvements for the MeganeX 8K. For detailed documentation on all shader features, configuration options, and technical implementation details, see the [Custom Shader Documentation](Custom-Shader.md).

### Quick Summary

The custom shader is **disabled by default** because it has the potential to break with future versions of SteamVR. When enabled (both the master toggle and "Enable for MeganeX 8K"), it provides:

- **Subpixel Shift**: Dramatically improves sharpness (up to 500%) by sampling each subpixel at its correct physical position on the hexagonal display layout
- **sRGB Color Correction**: Corrects oversaturated colors by mapping sRGB content to the appropriate portion of the DCI-P3 color gamut
- **Additional Features**: Contrast adjustment (including per-eye), saturation control, gamma correction, multiple sampling filters, lens color correction, and more

See the [Custom Shader Documentation](Custom-Shader.md) for complete feature documentation.
