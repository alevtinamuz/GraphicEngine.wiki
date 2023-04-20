There is some information about classes in the Graphic Engine project. 🐬

***

# **Classes**

**There are four classes for working with dimensions:**

* [Matrix](https://github.com/alevtinamuz/GraphicEngine/wiki/Classes./_edit#matrix)

* [Vector](https://github.com/alevtinamuz/GraphicEngine/wiki/Classes./_edit#vector)

* [Point](https://github.com/alevtinamuz/GraphicEngine/wiki/Classes./_edit#point)

* [VectorSpace](https://github.com/alevtinamuz/GraphicEngine/wiki/Classes./_edit#vectorspace)

* [CoordinateSystem](https://github.com/alevtinamuz/GraphicEngine/wiki/Classes./_edit#coordinatesystem)

**This command will import this classes:**

```python
from math_classes import *
```

***

# **Matrix**

**Fields:**

* `elements` - return elements of given matrix in `list[list[float]]` type.

* `rows` - return number of rows of given matrix.

* `columns` - return number of columns of given matrix.

**Initialization example:**

```python
matrix = Matrix([[1.0, 2.0],
                 [3.0, 4.0],
                 [5.0, 6.0]]).

# elements = [[1.0, 2.0], [3.0, 4.0], [5.0, 6.0]]
# rows = 3
# columns = 2
```

**Methods:**

* `determinant(Matrix)` -> `float` - find a determinant of given matrix.

* `inverse(Matrix)` -> `Matrix` - calculates and returns the inverse version of given matrix.

* `transpose(Matrix)` -> `Matrix` - returns a transposed version of given matrix.

* `identity(size: int)` -> `Matrix` - returns an identity matrix specified size (n×n).

* `gram(Matrix)` -> `Matrix` - returns a gram matrix created from a given matrix.

* `rotate(i element: int, j element: int, angle: float)` -> `Matrix` - returns a rotated matrix in n-dimensional space. 

> Explanation for methods description: `method_name(parameter: input_type)` -> `output_type`

**Available matrix operations:**

* `Matrix` + `Matrix` -> `Matrix`

* `Matrix` - `Matrix` -> `Matrix`

* `Matrix` * `float` -> `Matrix`

* `float` * `Matrix` -> `Matrix`

* `Matrix` * `Matrix` -> `Matrix`

> The operation of multiplying two matrices is feasible only if the number of columns 
in the first multiplier is equal to the number of rows in the second.

* `Matrix` == `Matrix` -> `bool`

* `~Matrix` -> `Matrix` 
> Operator `~` returns inverse matrix.

* `Matrix` / `float` -> `Matrix`

**Usage example:**

```python
from math_classes import *

matrix_1 = Matrix([[2.0, 3.0],
                   [5.1, 3.8],
                   [8.5, 8.0]])

matrix_2 = Matrix([[2.0, 3.0],
                   [5.1, 3.8],
                   [8.5, 8.0]])

matrix_determinant = matrix_1.determinant()
matrix_inverse = matrix_1.inverse() 
# or matrix_inverse = ~matrix_1
matrix_transpose = matrix_1.transpose()
matrix_identity = Matrix.identity(5)
matrix_gram = matrix_1.gram()
rotation_matrix = matrix_1.rotate(1, 0, 90)

matrix_additional = matrix_1 + matrix_2
matrix_difference = matrix_1 - matrix_2
multiply_matrix_by_scalar = 5 * matrix_1 * 8
multiplying_of_two_matrices = matrix_1 * matrix_2
# The operation of multiplying two matrices is feasible only if the number of columns 
# in the first multiplier is equal to the number of rows in the second.
matrix_division = matrix_1 / 8
```

***

# **Vector**

**Fields:**

* `vector` - returns elements of given vector in `list[float]` or `list[list[float]]` type.

* `dimension` - returns size of given vector.

* `is_transpose` - returns a `bool` value (if vector is horizontal = False, if vector is vertical = True).

**Initialization example:**

```python
vector_1 = Vector([1.0, 2.0, 3.0])

#vector = [1.0, 2.0, 3.0]
#dimension = 3
#is_transpose = False

vector_2 = Vector([1.0], [2.0], [3.0])
#vector = [[1.0], [2.0], [3.0]]
#dimension = 3
#is_transpose = True
```

**Methods:**

> Methods of `Vector` are inherited from `Matrix`.

* `as_matrix(Vector)` -> `Matrix` - returns a matrix version of given vector.

* `scalar_product(Vector, Vector)` -> `float` - returns scalar product of two given vectors.

* `vector_product(Vector, Vector)` -> `Vector` - returns vector product of two given vectors.

* `length(Vector)` -> `float` - returns length of given vector.

* `transpose(Vector)` -> `Vector` - returns transpose version of given vector.

* `rotate(i element: int, j element: int, angle: float)` -> `Vector` - returns a rotated Vector in n-dimensional space. 

> Explanation for methods description: `method_name(parameter: input_type)` -> `output_type`

**Available matrix operations:**

* `Vector` + `Vector` -> `Vector`

* `Vector` - `Vector` -> `Vector`

* `Vector` * `float` -> `Vector`

* `float` * `Vector` -> `Vector`

* `Vector` * `Vector` -> `Vector`

> The operation of multiplying two vector is feasible only if the number of columns 
in the first multiplier is equal to the number of rows in the second.

* `Matrix` == `Matrix` -> `bool`

* `Vector` % `Vector` -> `float`

> Operator `%` returns scalar product of two given vectors.

* `Vector` ** `Vector` -> `Vector`

> Operator `**` returns vector product of two given vectors.

* `Vector` / `float` -> `float`

**Usage example:**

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

***

# **Point**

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

# **VectorSpace**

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

# **CoordinateSystem**

Fields:

> initial_point - return a point of Point type, that if fundamental in coordinate system.

> vs - return a VectorSpace type object.

Initialization example:
```
point = Point([1, 2, 3])
vector_space = VectorSpace([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])
coordinate_system = CoordinateSystem(point, vector_space)
```