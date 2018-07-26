_[[mojo3d:|mojo3d]]:[[mojo3d|mojo3d]].[[mojo3d.Model|Model]].LoadBoned_
##### Function LoadBoned:[[mojo3d:mojo3d.Model|Model]]( path:[[monkey:monkey.types.String|String]] )
Loads a boned model from a file path.

On its own, mojo3d can only load gltf2 format mesh and model files.

To add more formats, #import the mojo3d-assimp module into your app, eg:

```
```

This will allow you to load any format supported by the assimp module.

However, importing the assimp module into your app will also increase its size.
