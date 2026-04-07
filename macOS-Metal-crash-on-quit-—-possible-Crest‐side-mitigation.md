I've been tracking a macOS quit crash (CMD+Q) that Unity has confirmed is triggered by Crest's WaterRenderer being active at shutdown. The issue is filed as [UUM-136306](https://issuetracker.unity3d.com/product/unity/issues/guid/UUM-136306) and recently fixed in Unity 6000.3.12f1 / 6000.6.0a1, but it hasn't been backported to 6000.4.x or 6000.5.x yet.                  
                                                            
The crash: On macOS, Unity's Mono runtime calls fork() during shutdown. The forked child inherits active Metal GPU state and crashes in GfxDeviceMetalBase::~GfxDeviceMetalBase() trying to dealloc a MTLCommandEncoder. Crash signature: "multi-threaded process forked", "BUG IN CLIENT OF LIBPLATFORM: Destroying semaphore failed".  The user-side experience is that the standalone Crest-using app hangs on CM+Q and must be force-quit.                    

Why Crest is involved: At the time of the fork, Crest still holds active GPU resources — specifically the SimulationBuffer (CommandBuffer) which is never explicitly released, camera render callbacks that may still be building GPU work, and various RenderTextures. There is no OnApplicationQuit() handler in WaterRenderer to release these before Unity's engine-level shutdown.

Suggested mitigation: Adding an OnApplicationQuit() to WaterRenderer (or a companion component) that, on macOS only:
                                                                                                        
  1. Unregisters all camera render callbacks (beginCameraRendering, endCameraRendering, Camera.onPreCull, Camera.onPostRender)
  2. Clears and releases SimulationBuffer and any legacy command buffers (_ScreenSpaceShadowMapBuffer, _UpdateColorDepthTexturesBuffer)                                                                      
  3. Calls Disable() and Destroy() early to release ComputeBuffers, RenderTextures, and FFT resources
                                                                                                        
This would reduce or eliminate the Metal GPU state that the forked child inherits, sidestepping the crash on Unity versions that don't yet have the engine-level fix.                                     
                                                                                                        
Happy to test any patch on my end — I have a reliable reproduction case. The Unity tracker entry is [here](https://issuetracker.unity3d.com/product/unity/issues/guid/UUM-136306). 