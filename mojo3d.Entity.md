_[[mojo3d:|mojo3d]]:[[mojo3d|mojo3d]].Entity_
##### Class Entity Extends [[mojo3d:mojo3d.DynamicObject|DynamicObject]] Abstract
The Entity class.

| Fields | |
|:---|:---|
| [[Collided|Collided]] | Collided signal. |
| [[Copied|Copied]] | Copied signal. |
| [[Destroyed|Destroyed]] | Destroyed signal. |
| [[Hidden|Hidden]] | Hidden signal. |
| [[Shown|Shown]] | Shown signal. |

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new entity. |

| Properties | |
|:---|:---|
| [[Alpha|Alpha]] | Master alpha. |
| [[Basis|Basis]] | World space basis matrix. |
| [[Children|Children]] | Array of child entities. _(read only)_ |
| [[Color|Color]] | Master color. |
| [[Components|Components]] | Array of attached components. _(read only)_ |
| [[InverseMatrix|InverseMatrix]] | Inverse world space transformation matrix. _(read only)_ |
| [[LastCopy|LastCopy]] | Last copy. _(read only)_ |
| [[LocalBasis|LocalBasis]] | Local space basis matrix. |
| [[LocalMatrix|LocalMatrix]] | Local space transformation matrix. |
| [[LocalPosition|LocalPosition]] | Local space position. |
| [[LocalScale|LocalScale]] | Local space scale. |
| [[Matrix|Matrix]] | World space transformation matrix. |
| [[Name|Name]] | Entity name. |
| [[NumChildren|NumChildren]] | Number of child entities. _(read only)_ |
| [[Parent|Parent]] | Parent entity. |
| [[Position|Position]] | World space position. |
| [[ReallyVisible|ReallyVisible]] | True if entity and all parents are visible. _(read only)_ |
| [[Scale|Scale]] | World space scale. |
| [[Seq|Seq]] | Sequence id. _(read only)_ |
| [[Visible|Visible]] | Visibility flag. |

| Methods | |
|:---|:---|
| [[AddComponent|AddComponent]] | Attaches a component to the entity. |
| [[Copy|Copy]] | Creates a copy of the entity. |
| [[Destroy|Destroy]] | Destroys the entity and all of its children. |
| [[Find|Find]] | Finds an entity with the given name. |
| [[GetComponent|GetComponent]] | Gets a component of a given type attached to the entity. |
| [[GetComponents|GetComponents]] |  |
| [[NumComponents|NumComponents]] | Gets the number of components of a given type attached to the entity. |

| Protected methods | |
|:---|:---|
| [[CopyTo|CopyTo]] | Helper method for copying an entity. |
| [[OnHide|OnHide]] | Invoked when entity transitions from visible->hidden. |
| [[OnShow|OnShow]] | Invoked when entity transitions from hidden->visible. |
