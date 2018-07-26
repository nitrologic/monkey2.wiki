_[[std:|std]]:[[std.geom|std.geom]].Mat3<T>_
##### Struct Mat3<T>
The generic Mat3 class provides support for 3x3 matrices.

| Fields | |
|:---|:---|
| [[i|i]] | The first row of the matrix. |
| [[j|j]] | The second row of the matrix. |
| [[k|k]] | The third row of the matrix. |

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new Matrix. |

| Properties | |
|:---|:---|
| [[Determinant|Determinant]] | The determinant of the matrix. _(read only)_ |

| Methods | |
|:---|:---|
| [[OpMul|Operator *]] | Multiplies the matrix by another matrix. |
| [[OpSub|Operator -]] | Computes the inverse of the matrix. |
| [[Cofactor|Cofactor]] |  |
| [[GetColumn|GetColumn]] | Gets a column of the matrix. |
| [[GetPitch|GetPitch]] |  |
| [[GetRoll|GetRoll]] |  |
| [[GetRotation|GetRotation]] | Computes the pitch, yaw and roll angles of rotation in radians. |
| [[GetRow|GetRow]] | Gets a row of the matrix. |
| [[GetScaling|GetScaling]] | Computes the scaling term of the matrix. |
| [[GetYaw|GetYaw]] |  |
| [[Orthogonalize|Orthogonalize]] | Orthogonalizes the matrix. |
| [[Rotate|Rotate]] | Rotates the matrix by euler angles or a quaternion. |
| [[Scale|Scale]] | Scales the matrix. |
| [[To|Operator To]] | Converts the matrix to a matrix of another type, or to a quaternion or printable string. |
| [[OpXor|Operator ~]] | Computes the transpose of the matrix. |

| Functions | |
|:---|:---|
| [[Pitch|Pitch]] | Creates a pitch rotation matrix. |
| [[Roll|Roll]] | Creates a yaw rotation matrix. |
| [[Rotation|Rotation]] | Creates a rotation matrix from euler angles or a quat. |
| [[Scaling|Scaling]] | Creates a scaling matrix. |
| [[Yaw|Yaw]] | Creates a yaw rotation matrix. |
