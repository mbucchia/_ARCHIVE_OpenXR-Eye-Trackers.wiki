# Integrating to your project as an explicit OpenXR API layer

Here we show how a developer could integrate eye tracking support into their Unity application, and ship it with the _OpenXR-Eye-Trackers_ API layer. Similar ideas can be applied to any other middleware or game engine.

1) Add the OpenXR feature to load the API layer. Create a C# script with the following content:

```cs
using System;
using System.IO;
using UnityEditor;

#if UNITY_EDITOR
using UnityEditor.XR.OpenXR.Features;
#endif

namespace UnityEngine.XR.OpenXR.Features.OpenXREyeTrackers
{
#if UNITY_EDITOR
    [OpenXRFeature(UiName = "OpenXR-Eye-Trackers API layer",
        BuildTargetGroups = new[] { BuildTargetGroup.Standalone, BuildTargetGroup.WSA },
        Company = "Unity",
        Desc = "Enables the OpenXR-Eye-Trackers API layer.",
        DocumentationLink = "",
        FeatureId = "com.unity.openxr.features.openxr_eye_trackers",
        OpenxrExtensionStrings = "",
        Version = "1")]
#endif
    public class OpenXREyeTrackersFeature : OpenXRFeature
    {
        protected override IntPtr HookGetInstanceProcAddr(IntPtr func)
        {
            Environment.SetEnvironmentVariable("XR_ENABLE_API_LAYERS", "XR_APILAYER_MBUCCHIA_eye_trackers");
            Environment.SetEnvironmentVariable("XR_API_LAYER_PATH", Path.Combine(Application.dataPath, "API-Layers"));
            return base.HookGetInstanceProcAddr(func);
        }
    }
}
```

2) Copy the content of the `DeveloperPackage.zip` (to be found in the [Releases](https://github.com/mbucchia/OpenXR-Eye-Trackers/releases)) to your `Assets` folder, under `API-Layers`:

  ![image](https://github.com/mbucchia/OpenXR-Eye-Trackers/assets/69611560/101fbc19-eee9-45b9-8e2d-4d0c9ae23085)

3) Enable the feature in the 'Project Settings' -> 'XR Plug-in Management' -> 'OpenXR':
 
  ![image](https://github.com/mbucchia/OpenXR-Eye-Trackers/assets/69611560/d9c845fb-66a8-4393-ad58-61beb0659cd7)

4) Add the 'Eye Gaze Interaction Profile' to the project:

  ![image](https://github.com/mbucchia/OpenXR-Eye-Trackers/assets/69611560/4c65524e-8f09-47df-980f-495d516bfe4b)

5) Create an empty GameObject under your XRRig and add the 'Tracked Post Driver (Input System)' component. Configure the component to take 'Position Input' from the source `<EyeGaze>/pose/position` and 'Rotation Input from the source `<EyeGaze>/pose/rotation`. Refer to the [Eye Gaze Interaction](https://docs.unity3d.com/Packages/com.unity.xr.openxr@1.0/manual/features/eyegazeinteraction.html) documentation.

  ![image](https://github.com/mbucchia/OpenXR-Eye-Trackers/assets/69611560/b03411f4-9fe7-4839-88dc-b1386b553882)

6) Create a 3D Object (eg: Cube) under the GameObject created above, and add a transform position of Z=10. This will put the cube following your gaze in front of the camera.

  ![image](https://github.com/mbucchia/OpenXR-Eye-Trackers/assets/69611560/bcfd9558-6786-4b57-83f6-27c3e86b80c3)

You are now ready to ship your application with eye tracking support that will work on HP Reverb G2 Omnicept, Varjo Aero, Meta Quest Pro, Pimax Crystal and Vive Pro Eye!

# Fallback to runtime support

If the API layer detects that any upstream API layer and/or the OpenXR runtime is advertising its own support for `XR_EXT_eye_gaze_interaction`, the API layer will enter passthrough mode and give precedence to that implementation of the extension.

The exception to this rule is with the Windows Mixed Reality runtime, where `XR_EXT_eye_gaze_interaction` is not functional.

# OpenXR Conformance

The API layer passed all [OpenXR conformance tests](https://github.com/KhronosGroup/OpenXR-CTS) (at v1.0.27.0) on HP Reverb G2 Omnicept with Windows Mixed Reality as the backing OpenXR runtime.
