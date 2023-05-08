There is some information about classes in the Graphic Engine project. 🐬

***

# **What classes?**


## **Math classes**


### **There are four classes for working with dimensions:**

* [Matrix](https://github.com/alevtinamuz/GraphicEngine/wiki/Classes#matrix)

* [Vector](https://github.com/alevtinamuz/GraphicEngine/wiki/Classes#vector)

* [Point](https://github.com/alevtinamuz/GraphicEngine/wiki/Classes#point)

* [VectorSpace](https://github.com/alevtinamuz/GraphicEngine/wiki/Classes#vectorspace)

* [CoordinateSystem](https://github.com/alevtinamuz/GraphicEngine/wiki/Classes#coordinatesystem)

***

### **How to import this classes:**

```python
from lib.Math.LowLevelMath import *
```
***

### **Matrix**

**Fields:**

* `elements` - contains elements of given matrix in `list[list[float]]` type.

* `rows` - contains count of rows of given matrix.

* `columns` - contains count of columns of given matrix.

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
from lib.Math.LowLevelMath import *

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

### **Vector**

**Fields:**

* `vector` - contains elements of given vector in `list[float]` or `list[list[float]]` type.

* `dimension` - contains dimension of given vector.

* `is_transpose` - contains a `bool` value (if vector is horizontal = False, if vector is vertical = True).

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

```python
from lib.Math.LowLevelMath import *

vector_1 = Vector([1, 2, 3])
vector_2 = Matrix([1, 2, 4])

vector_as_matrix = vector_1.as_matrix()
vectors_scalar_product = vector_1.scalar_product(vector_2)
# or vectors_scalar_product = vector_1 % vector_2
vectors_vector_product = vector_1.vector_product(vector_2)
# or vectors_vector_product = vector_1 ** vector_2
vector_length = vector_1.length()
vector_transpose = vector_1.transpose()
rotation_matrix = vector_1.rotate(1, 0, 90)

vectors_additional = vector_1 + vectors_2
vectors_difference = vector_1 - vector_2
multiply_vector_by_scalar = 5 * vector_1 * 8
multiplying_of_two_vectors = matrix_1 * matrix_2
# The operation of multiplying two matrices is feasible only if the number of columns 
# in the first multiplier is equal to the number of rows in the second.
vectors_equal = (vector_1 == vetor_2)
vector_division = vector_1 / 5
```

***

### **Point**

**Fields:**

* dimension - contains dimension of given point.

**Initialization example:**

```python
point = Point([1.0, 2.0, 3.0])
# dimension = 3
```

**Available point operations:**

* `Point` - `Vector` -> `Point`

* `Point` + `Vector` -> `Point`

* `Vector` + `Point` -> `Point`

**Usage example:**

```python
from lib.Math.LowLevelMath import *

point = Point([1, 2, 3])
vector = Vector([1, 2, 4])

additional_vector_with_point = vector + point
additional_point_with_vector = point + vector
difference_point_with_vector = point - vector
```

***

### **VectorSpace**

**Fields:**

* basis - contains `Matrix` of basis vectors.

* size - contains size of basis.

**Initialization example:**

```python
vector_space = VectorSpace([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])

# basis = Matrix([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])
# size = 3
```

**Methods:**

* `scalar_product(VectorSpace, Vector, Vector)` -> `float` - returns scalar product of the gram matrix composed of a basis and two vectors.

*  `as_vector(VectorSpace, Point)` -> `Vector` - splits a point by a basis vectors.

**Usage example:**

```python
from lib.Math.LowLevelMath import *

vector_space = VectorSpace([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])
vector_1 = Vector([1.0, 2.0, 3.0])
vector_2 = Vector([2.0, 4.0, 6.0])

scalar_product = vector_space.scalar_product(vector_1, vector_2)
as_vector = vector_space.as_vector
```

***

### **CoordinateSystem**

**Fields:**

* `point` - contains Point.

* `vector_space` - contains VectorSpace.

**Initialization example:**

```python
from lib.Math.LowLevelMath import *

point = Point([1.0, 2.0, 3.0])
vector_space = VectorSpace([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])
```

***

## **Engine classes**