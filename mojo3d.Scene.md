_[[mojo3d:|mojo3d]]:[[mojo3d|mojo3d]].Scene_
##### Class Scene
The Scene class.

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new scene. |

| Properties | |
|:---|:---|
| [[AmbientLight|AmbientLight]] | Ambient diffuse lighting. |
| [[CSMSplits|CSMSplits]] | Array containing the cascaded shadow map frustum splits for directional light shadows. |
| [[ClearColor|ClearColor]] | The clear color. |
| [[Editable|Editable]] |  _(read only)_ |
| [[Editing|Editing]] |  |
| [[EnvColor|EnvColor]] |  |
| [[EnvTexture|EnvTexture]] | The environment texture. |
| [[FogColor|FogColor]] |  |
| [[FogFar|FogFar]] |  |
| [[FogNear|FogNear]] |  |
| [[Jsonifier|Jsonifier]] |  _(read only)_ |
| [[MaxSubSteps|MaxSubSteps]] | Number of update steps. |
| [[ShadowAlpha|ShadowAlpha]] |  |
| [[SkyColor|SkyColor]] | The sky color. |
| [[SkyTexture|SkyTexture]] | The sky texture. |
| [[UpdateRate|UpdateRate]] | Update rate. |
| [[World|World]] |  _(read only)_ |

| Methods | |
|:---|:---|
| [[AddPostEffect|AddPostEffect]] | Adds a post effect to the scene. |
| [[DestroyAllEntities|DestroyAllEntities]] | Destroys all entities in the scene. |
| [[FindEntity|FindEntity]] | Finds an entity in the scene. |
| [[GetPostEffects|GetPostEffects]] |  |
| [[GetRootEntities|GetRootEntities]] | Enumerates all entities in the scene with null parents. |
| [[LoadTexture|LoadTexture]] |  |
| [[RayCast|RayCast]] |  |
| [[RemovePostEffect|RemovePostEffect]] | Removes a post effect from the scene |
| [[Render|Render]] | Renders the scene to	a canvas. |
| [[Save|Save]] | Saves the scene to a mojo3d scene file |
| [[Start|Start]] | Starts the scene. |
| [[Update|Update]] | Updates the scene. |

| Functions | |
|:---|:---|
| [[GetCurrent|GetCurrent]] | Gets the current scene. |
| [[Load|Load]] | Loads a mojo3d scene file and makes it current |
| [[SetCurrent|SetCurrent]] | Sets the current scene. |
