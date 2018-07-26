_[[mojo3d:|mojo3d]]:[[mojo3d|mojo3d]].Mesh_
##### Class Mesh Extends [[std:std.resource.Resource|std.resource.Resource]]
The Mesh class.

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new mesh. |

| Properties | |
|:---|:---|
| [[Bounds|Bounds]] | Mesh bounding box. _(read only)_ |
| [[NumIndices|NumIndices]] | Total number of indices. _(read only)_ |
| [[NumMaterials|NumMaterials]] | Number of materials. _(read only)_ |
| [[NumVertices|NumVertices]] | Number of vertices. _(read only)_ |

| Methods | |
|:---|:---|
| [[AddMaterials|AddMaterials]] | Adds materials to the mesh. |
| [[AddMesh|AddMesh]] | Adds a mesh to this mesh. |
| [[AddTriangle|AddTriangle]] | Adds a single triangle the mesh. |
| [[AddTriangles|AddTriangles]] | Adds triangles to the mesh. |
| [[AddVertex|AddVertex]] | Adds a single vertex. |
| [[AddVertices|AddVertices]] | Adds vertices. |
| [[Clear|Clear]] | Clears the mesh. |
| [[ClearVertices|ClearVertices]] | Clear the mesh vertices. |
| [[Compact|Compact]] | Compacts the mesh. |
| [[CopyTexCoords|CopyTexCoords]] | Copies texcoord0 to texcoord1. |
| [[FitVertices|FitVertices]] | Fits all vertices in the mesh to a box. |
| [[FlipTriangles|FlipTriangles]] | Flips all triangles. |
| [[GetAllIndices|GetAllIndices]] |  |
| [[GetIndices|GetIndices]] | Get indices for a material id. |
| [[GetVertex|GetVertex]] | Gets a single vertex. |
| [[GetVertices|GetVertices]] | Gets all vertices as an array. |
| [[ResizeVertices|ResizeVertices]] |  |
| [[ScaleTexCoords|ScaleTexCoords]] | Scales texture coordinates. |
| [[SetTriangle|SetTriangle]] |  |
| [[SetTriangles|SetTriangles]] | Sets tthe triangles for a material in the mesh. |
| [[SetVertex|SetVertex]] | Sets a single vertex. |
| [[SetVertices|SetVertices]] | Sets a range of vertices. |
| [[TransformVertices|TransformVertices]] | Transforms all vertices in the mesh. |
| [[UpdateNormals|UpdateNormals]] | Updates mesh normals. |
| [[UpdateTangents|UpdateTangents]] | Updates mesh tangents. |

| Functions | |
|:---|:---|
| [[Load|Load]] | Loads a mesh from a file. |
