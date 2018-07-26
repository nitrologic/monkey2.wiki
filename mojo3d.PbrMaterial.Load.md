_[[mojo3d:|mojo3d]]:[[mojo3d|mojo3d]].[[mojo3d.PbrMaterial|PbrMaterial]].Load_
##### Function Load:[[mojo3d:mojo3d.PbrMaterial|PbrMaterial]]( path:[[monkey:monkey.types.String|String]],textureFlags:[[mojo:mojo.graphics.TextureFlags|mojo.graphics.TextureFlags]]=(TextureFlags.WrapST|TextureFlags.FilterMipmap) )
Loads a PbrMaterial from a 'file'.

A .pbr file is actually a directory containing a number of textures in png format. These textures are:

color.png (required)
emissive.png
metalness.png
roughness.png
occlusion.png
normal.png
