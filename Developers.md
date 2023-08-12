# Integrating to your project as an explicit OpenXR API layer

_Coming soon_

# Fallback to runtime support

If the API layer detects that any upstream API layer and/or the OpenXR runtime is advertising its own support for `XR_EXT_eye_gaze_interaction`, the API layer will enter passthrough mode and give precedence to that implementation of the extension.

The exception to this rule is with the Windows Mixed Reality runtime, where `XR_EXT_eye_gaze_interaction` but not functional.

# OpenXR Conformance

The API layer passed all [OpenXR conformance tests](https://github.com/KhronosGroup/OpenXR-CTS) (at v1.0.27.0) on HP Reverb G2 Omnicept with Windows Mixed Reality as the backing OpenXR runtime.
