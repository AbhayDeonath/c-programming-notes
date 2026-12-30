# Matrix Addition and Subtraction

## What is it?

Matrix addition and subtraction are operations in which corresponding elements of two matrices are added or subtracted.

Both matrices must have the same number of rows and columns.

## Example

Consider two 3 × 3 matrices:

**Matrix A:**
```text
1 2 3
4 5 6
7 8 9
```

**Matrix B:**
```text
9 8 7
6 5 4
3 2 1
```

### Addition

Add the corresponding elements of both matrices.

```text
  1   2   3       9   8   7      10  10  10
  4   5   6   +   6   5   4  =   10  10  10
  7   8   9       3   2   1      10  10  10
```

### Subtraction

Subtract the corresponding elements of Matrix B from Matrix A.

```text
  1   2   3       9   8   7      -8  -6  -4
  4   5   6   -   6   5   4  =   -2   0   2
  7   8   9       3   2   1       4   6   8
```

## Logic in C

- Addition: `sum[i][j] = A[i][j] + B[i][j]`
- Subtraction: `difference[i][j] = A[i][j] - B[i][j]`

Use nested loops to perform the operations on corresponding elements.

## C Program

```c
#include <stdio.h>

int main(void)
{
    int A[3][3] = {
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9}
    };

    int B[3][3] = {
        {9, 8, 7},
        {6, 5, 4},
        {3, 2, 1}
    };

    int sum[3][3], difference[3][3];

    // Perform addition and subtraction.
    for (int i = 0; i < 3; i++)
    {
        for (int j = 0; j < 3; j++)
        {
            sum[i][j] = A[i][j] + B[i][j];
            difference[i][j] = A[i][j] - B[i][j];
        }
    }

    // Print Matrix A.
    printf("Matrix A:\n");

    for (int i = 0; i < 3; i++)
    {
        for (int j = 0; j < 3; j++)
        {
            printf("%3d ", A[i][j]);
        }
        printf("\n");
    }

    // Print Matrix B.
    printf("\nMatrix B:\n");

    for (int i = 0; i < 3; i++)
    {
        for (int j = 0; j < 3; j++)
        {
            printf("%3d ", B[i][j]);
        }
        printf("\n");
    }

    // Print addition result.
    printf("\nAddition of Matrices:\n");

    for (int i = 0; i < 3; i++)
    {
        for (int j = 0; j < 3; j++)
        {
            printf("%3d ", sum[i][j]);
        }
        printf("\n");
    }

    // Print subtraction result.
    printf("\nSubtraction of Matrices (A - B):\n");

    for (int i = 0; i < 3; i++)
    {
        for (int j = 0; j < 3; j++)
        {
            printf("%3d ", difference[i][j]);
        }
        printf("\n");
    }

    return 0;
}
```

## Output

```text
Matrix A:
  1   2   3
  4   5   6
  7   8   9

Matrix B:
  9   8   7
  6   5   4
  3   2   1

Addition of Matrices:
 10  10  10
 10  10  10
 10  10  10

Subtraction of Matrices:
 -8  -6  -4
 -2   0   2
  4   6   8
```

## Important Points

- Both matrices must have the same dimensions.
- Operations are performed on corresponding elements.
- Subtraction order matters: A - B is not the same as B - A.
