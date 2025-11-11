## Tasks

### Task 1: Complex Number Addition

```python
Complex = tuple[float, float]

def complex_add(c1: Complex, c2: Complex) -> Complex:
    match c1, c2:
        case (a1, b1), (a2, b2):
            return (a1 + a2, b1 + b2)
```

Adds two complex numbers.

### Task 2: Complex Number Subtraction

```python
def complex_sub(c1: Complex, c2: Complex) -> Complex:
    match c1, c2:
        case (a1, b1), (a2, b2):
            return (a1 - a2, b1 - b2)
```

Subtracts the second complex number from the first.

### Task 3: Complex Number Multiplication

```python
def complex_mul(c1: Complex, c2: Complex) -> Complex:
    match c1, c2:
        case (a1, b1), (a2, b2):
            return (a1*a2 - b1*b2, a1*b2 + a2*b1)
```

Multiplies two complex numbers.

### Task 4: Complex Conjugate

```python
def complex_conj(c: Complex) -> Complex:
    match c:
        case (a, b):
            return (a, -b)
```

Returns the complex conjugate.

### Task 5: Complex Absolute Value

```python
from math import sqrt

def complex_abs(c: Complex) -> float:
    match c:
        case (a, b):
            return sqrt(a**2 + b**2)
```

Calculates the magnitude of a complex number.

### Task 6: Vector Norm (2D)

```python
Vector2 = tuple[float, float]

def vector_norm(v: Vector2) -> float:
    match v:
        case (x, y):
            return sqrt(x**2 + y**2)
```

Computes the Euclidean norm of a 2D vector.

### Task 7: Vector Dot Product

```python
def vector_dot(v1: Vector2, v2: Vector2) -> float:
    match v1, v2:
        case (x1, y1), (x2, y2):
            return x1*x2 + y1*y2
```

Calculates the dot product of two 2D vectors.

### Task 8: Vector Cross Product (2D)

```python
def vector_cross(v1: Vector2, v2: Vector2) -> float:
    match v1, v2:
        case (x1, y1), (x2, y2):
            return x1*y2 - y1*x2
```

Computes the 2D cross product (scalar value).

### Task 9: 2x2 Matrix Determinant

```python
Matrix2 = tuple[tuple[float, float], tuple[float, float]]

def matrix_det(m: Matrix2) -> float:
    match m:
        case ((a, b), (c, d)):
            return a*d - b*c
```

Calculates the determinant of a 2x2 matrix.

### Task 10: 2x2 Matrix Inverse

```python
def matrix_inv(m: Matrix2) -> Matrix2 | None:
    match m:
        case ((a, b), (c, d)):
            det = a*d - b*c
            if det == 0:
                return None
            return ((d/det, -b/det), (-c/det, a/det))
```

Computes the inverse of a 2x2 matrix if it exists.

### Task 11: 2x2 Matrix Multiplication

```python
def matrix_mul(m1: Matrix2, m2: Matrix2) -> Matrix2:
    match m1, m2:
        case ((a1, b1), (c1, d1)), ((a2, b2), (c2, d2)):
            return (
                (a1*a2 + b1*c2, a1*b2 + b1*d2),
                (c1*a2 + d1*c2, c1*b2 + d1*d2)
            )
```

Multiplies two 2x2 matrices.

## Main Function

```python
if __name__ == "__main__":
    c1 = (3.0, 4.0)
    c2 = (1.0, -2.0)
    print("c1 + c2 =", complex_add(c1, c2))
    print("c1 - c2 =", complex_sub(c1, c2))
    print("c1 * c2 =", complex_mul(c1, c2))
    print("conj(c1) =", complex_conj(c1))
    print("|c1| =", complex_abs(c1))

    v1 = (2.0, 3.0)
    v2 = (4.0, -1.0)
    print("||v1|| =", vector_norm(v1))
    print("v1 • v2 =", vector_dot(v1, v2))
    print("v1 × v2 =", vector_cross(v1, v2))

    m1 = ((1, 2), (3, 4))
    m2 = ((0, 1), (1, 0))
    print("det(m1) =", matrix_det(m1))
    print("inv(m1) =", matrix_inv(m1))
    print("m1 * m2 =", matrix_mul(m1,
```
