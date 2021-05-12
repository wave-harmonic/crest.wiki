## Rendering Transparent Object Behind Surface

@Cotanius on Discord shared a solution ([source](https://programmer.group/some-learning-tidy-ups-for-unity-commandbuffer.html)) for solving their transparency issue by rendering the transparent object before the transparent pass.

![s](https://cdn.discordapp.com/attachments/568134291540803595/842047744259784734/unknown.png)
Fixed and broken respectively.

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Rendering;

public class DamageRenderer : MonoBehaviour
{
    CommandBuffer mCacheCommandBuffer;
    public MeshRenderer testRenderer;
    void OnEnable()
    {
        mCacheCommandBuffer = new CommandBuffer();
        mCacheCommandBuffer.name = "DamageRenderCommandBuffer";
        mCacheCommandBuffer.DrawRenderer(testRenderer, testRenderer.material, 0, -1);
        Camera.main.AddCommandBuffer(CameraEvent.AfterSkybox, mCacheCommandBuffer);
    }

    void OnDisable()
    {
        Camera.main.RemoveCommandBuffer(CameraEvent.AfterSkybox, mCacheCommandBuffer);
        mCacheCommandBuffer.Dispose();
    }
}
```