_[[mojo:|mojo]]:[[mojo.graphics|mojo.graphics]].[[mojo.graphics.Image|Image]].LoadBump_
##### Function LoadBump:[[mojo:mojo.graphics.Image|Image]]( diffuse:[[monkey:monkey.types.String|String]],normal:[[monkey:monkey.types.String|String]],specular:[[monkey:monkey.types.String|String]],specularScale:[[monkey:monkey.types.Float|Float]]=1,flipNormalY:[[monkey:monkey.types.Bool|Bool]]=true,shader:[[mojo:mojo.graphics.Shader|Shader]]=Null,textureFlags:[[mojo:mojo.graphics.TextureFlags|TextureFlags]]=TextureFlags.FilterMipmap )
Loads a bump image from file(s).

`diffuse`, `normal` and `specular` are filepaths of the diffuse, normal and specular image files respectively.

`specular` can be null, in which case `specularScale` is used for the specular component. Otherwise, `specularScale` is used to modulate the red component of the specular texture.
