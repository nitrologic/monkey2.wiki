_[[mojo3d:|mojo3d]]:[[mojo3d|mojo3d]].Renderer_
##### Class Renderer
The mojo3d Renderer class.

A renderer is an object that renders scenes. There is normally only ever one renderer created and it is created for you automatically when required so you don't normally need to worry about renderers at all.

When a new renderer is created, the config setting `MOJO3D\_RENDERER` can be used to control the type of renderer created. Use "deferred" to create a deferred renderer and "foward" to create a forward renderer. See [[std:std.filesystem.SetConfig|SetConfig]] for more information about config settings. By default, a deferred renderer is created for desktop and web targets and a forward renderer for mobile targets.

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new renderer. |

| Properties | |
|:---|:---|
| [[CSMTextureSize|CSMTextureSize]] | Size of the cascaded shadow map texture. |
| [[Deferred|Deferred]] | True if renderer is using deferred rendering. _(read only)_ |
| [[PSMTextureSize|PSMTextureSize]] | Size of the cube texture used for point light shadow mapping. |

| Methods | |
|:---|:---|
| [[Render|Render]] |  |
| [[RenderBackground|RenderBackground]] |  |
| [[RenderCopy|RenderCopy]] |  |
| [[RenderCopyQuad|RenderCopyQuad]] |  |
| [[RenderDeferredFog|RenderDeferredFog]] |  |
| [[RenderDeferredLighting|RenderDeferredLighting]] |  |
| [[RenderDirectionalShadows|RenderDirectionalShadows]] |  |
| [[RenderInvertedQuad|RenderInvertedQuad]] |  |
| [[RenderOpaque|RenderOpaque]] |  |
| [[RenderOpaqueDeferred|RenderOpaqueDeferred]] |  |
| [[RenderOpaqueForward|RenderOpaqueForward]] |  |
| [[RenderOpaqueOps|RenderOpaqueOps]] |  |
| [[RenderPointShadows|RenderPointShadows]] |  |
| [[RenderPostEffects|RenderPostEffects]] |  |
| [[RenderQuad|RenderQuad]] |  |
| [[RenderRenderOps|RenderRenderOps]] |  |
| [[RenderSelfIlluminated|RenderSelfIlluminated]] |  |
| [[RenderSelfIlluminatedOps|RenderSelfIlluminatedOps]] |  |
| [[RenderShadowOps|RenderShadowOps]] |  |
| [[RenderSpotShadows|RenderSpotShadows]] |  |
| [[RenderTransparent|RenderTransparent]] |  |
| [[RenderTransparentOps|RenderTransparentOps]] |  |
| [[SortSpriteOps|SortSpriteOps]] |  |
| [[SortTransparentOps|SortTransparentOps]] |  |

| Functions | |
|:---|:---|
| [[GetCurrent|GetCurrent]] | Gets the current renderer. |
