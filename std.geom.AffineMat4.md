_[[std:|std]]:[[std.geom|std.geom]].AffineMat4<T>_
##### Struct AffineMat4<T>
The generic AffineMat4f class provides support for affine 4x4 matrices.

An affine 4x4 matrix is a 4x4 matrix whose right hand column is always 0,0,0,1.

Affine 4x4 matrices are often used for 3d transformations such as scaling, rotation and translation.

Unless otherwise noted, methods and operators always return a new vec3 containing the result, without modifying any parameters or 'self'.

This allows you to chain operators together easily just like 'real' expressions.

| Fields | |
|:---|:---|
| [[m|m]] | The matrix component of the matrix. |
| [[t|t]] | The translation component of the matrix. |

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new matrix. |

| Methods | |
|:---|:---|
| [[OpMul|Operator *]] | Multiplies the matrix by another matrix. |
| [[OpSub|Operator -]] | Inverts the matrix. |
| [[Rotate|Rotate]] | Applies a rotation transformation to the matrix. |
| [[Scale|Scale]] | Applies a scaling transformation to the matrix. |
| [[Translate|Translate]] | Applies a translation transformation to the matrix. |
| [[To|Operator To]] | Converts the matrix to a matrix of a different type, or a printable string. |
| [[OpXor|Operator ~]] | Transposes the matrix. |

| Functions | |
|:---|:---|
| [[Rotation|Rotation]] | Creates a matrix repsenting a rotation form eular angles or a quat. |
| [[Scaling|Scaling]] | Creates a matrix representing a scaling. |
| [[Translation|Translation]] | Creates a matrix representing a translation. |
