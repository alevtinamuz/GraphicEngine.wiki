There is some information about classes in the Graphic Engine project. 🐬

***

### **Classes**

There are four classes for working with dimensions:

* Matrix

* Vector

* Point

* VectorSpace

* CoordinateSystem

This command will import classes into code:

```python
from classes import *
```

***

### **Matrix**

Initialization example:

```python
matrix = Matrix([[1, 2], [3, 4]])
```

| 1 | 2 |
|:---:|:---:|
| 3 | 4 |

Initialization can be provided, using list[list[float]] and Vector.

Example of usage:

```python
from classes import *

matrix_1 = Matrix([[1, 2], [3, 4]])
matrix_2 = Matrix([[4, 5], [1, 2]])

mmatrix_3 = (matrix_1 + matrix_2).transpose()
matrix_3_transposed = matrix_3.transpose()
matrix_3_determinant = matrix_3.determinant()

m4 = ((matrix_1 * matrix_2)/matrix_3)*2

element = matrix_4[0][0]

matrix_1[0][0] = element

print(matrix_1.inverse())
```

Fields:

> data - return elements of given matrix in list[list[int, float]] type.

> rows - return number of rows of given matrix.

> columns - return number of columns of given matrix.

> Methods of Matrix are inherited in Vector.

All methods are called like that: <class_name>.<method_name>(<parameters>)

Explanation for methods description: <method_name>(<parameter>: <input_type>) -> <output_type>

Methods:

> zero_matrix(rows: int, columns: int) -> Matrix - create a matrix, filled with zeros and size, according to input parameters.

> identity_matrix(size: int) -> Matrix - create an identity matrix (it should be quadratic, so there is only one parameter of size).

> matrix.copy() -> Matrix - create a copy of matrix, given before '.'.

> transpose() -> Matrix - create a transposed version of given matrix.

> determinant() -> float - find a determinant of given matrix.

> inverse() -> Matrix - create an inverted of given matrix.

> gram() -> Matrix - create a gram matrix, bases in given matrix.

> rotate(axes_indecies: list[int], angle: float) -> Matrix - create a rotated matrix by two given axes and angle.

Also this class supports usual arithmetic operations, that are allowed with matrices. So are they:

> matrix_1 + matrix_2 -> Matrix

> matrix_1 - matrix_2 -> Matrix

> matrix_1 * matrix_2 -> Matrix (matrices should be of correct size, like: n x m * m x r, where n, m, r are of real type)

> matrix_1 == matrix2 -> Boolean

> matrix * {float, int} == {float, int} * matrix -> Matrix

> matrix_1 / matrix_2 -> Matrix (returns multiply of matrix1 and inverted matrix2)

> matrix / {int, float} -> Matrix

There are several functions, providing more comfort while working with that code. For example:

> matrix[i][j] - return an element, placed on row i and column j.

> matrix[i][j] = {float, int} - place an int or float element in row i and column j.

***

### **Vector**

Initialization example:

> vector_1 = Vector([1, 2, 3]) # horizontal vector

> vector_2 = Vector([1], [2], [3]) # vertical vector

Initialization can be provided, using list[list[float]] and Matrix.

Example of usage:
```
from classes import *

vector_1 = Vector([1, 2, 3])
vector_2 = Matrix([1, 2, 4])

vector_3 = (vector_1 + vector_2).transpose()
vector_3_transposed = vector_3.transpose()

scalar = (vector_1 & vector_3)*2

element = vector_4[0][0]

vector_1[0][0] = element

print(vector_1 ** vector_2)
```
Fields:

> values - return elements of given vector in list[int, float] or list[list[int, float]] type (depends on horizontal or vertical the vector is).

> size - return a size of given vector.

> is_transposed - return a boolean value (if given vector is horizontal, the field would be False, if vertical - True).

Methods of Vector are inherited from Matrix.

All methods are called like that: <class_name>.<method_name>(<parameters>)

Explanation for methods description: <method_name>(<parameter>: <input_type>) -> <output_type>

Methods:

> as_matrix() -> Matrix - return a matrix version of given vector.

> transpose() -> Vector - create a transposed version of given vector.

> rotate(axes_indecies: list[int], angle: float) -> Vector - create a rotated vector by two given axes and angle (n-dimensional rotation).

> len() -> {int, float} - return length of a vector.

Also this class supports usual arithmetic operations, that are allowed with matrices. So are they:

> vector_1 + vector_2 -> Vector

> vector_1 - vector_2 -> Vector

> vector_1 * vector_2 -> Vector (vector should be of correct size, like: 1xm * mx1, where m if of real type)

> vector_1 ** vector_2 -> Vector (vector product of given vectors in arbitrary VectorSpace)

> vector_1 & vector_2 -> {int, float} (scalar product of two given vectors)

> vector_1 == vector_2 -> Boolean

> vector * {float, int} == {float, int} * vector -> Vector

> vector / {int, float} -> Vector

There are several functions, providing more comfort while working with that code. For example:

> vector[i] - return an element, placed on position i.
> vector[i] = {float, int} - place an int or float element in position i.

***

### **Point**

Initialization example:

```
point = Point([1, 2, 3])
```
Fields:

> size - return a size of given point.

There are only three operations allowed within this class, due to geometric logic.

> point_1 == point_2 -> Boolean

> point + vector == vector + point -> Point

> point - vector -> Point

***

### **VectorSpace**

Initialization example:
```
vector_space = VectorSpace([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])
```
Initialization can be provided, using only list[Vector].

Fields:

> basis - return a Matrix of basis vectors.

> size - return a size of basis (number of vectors in basis).

Methods:

> scalar_product(vector_1: Vector, vector_2: Vector) -> {int, float} - return a scalar product in arbitrary VectorSpace.

> as_vector(point: Point) -> Vector - return a radius-vector of a given point in arbitrary VectorSpace.

***

### **CoordinateSystem**

Fields:

> initial_point - return a point of Point type, that if fundamental in coordinate system.

> vs - return a VectorSpace type object.

Initialization example:
```
point = Point([1, 2, 3])
vector_space = VectorSpace([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])
coordinate_system = CoordinateSystem(point, vector_space)
```