This is supplementary platform support information. Please see the [user guide](/crest-ocean/crest/blob/master/USERGUIDE.md) for more information.

## Xbox One

If you receive the following error:
> Crest requires graphic devices that support compute shaders

1. Place DirectX 12 at the top of the list of the [Graphics API](https://docs.unity3d.com/Manual/GraphicsAPIs.html) list.
2. For UWP apps, ensure that your app is [declared as _Game_](https://walbourn.github.io/directx-and-uwp-on-xbox-one/).

## Meta Quest

1. Follow _Meta_'s and/or _Unity_'s instructions to get setup with _Quest_ and _Unity_ development
2. _Crest_ does **not** support _OpenGL_. Make sure that _Vulkan_ is the only one in the [Auto Graphics API list](https://docs.unity3d.com/Manual/GraphicsAPIs.html). Be wary that if using the Oculus XR plugin, every time it is enabled in the XR project window it will add and set _OpenGL_ as the graphics API
3. Set the Depth Submission Mode to anything other than None if using OpenXR and _Underwater Renderer_ or _Transparency_

> **Important**
> <br> Built-in Renderer has a bug where the unity_StereoEyeIndex is not set so you cannot use _Transparency_ or _Underwater Renderer_.