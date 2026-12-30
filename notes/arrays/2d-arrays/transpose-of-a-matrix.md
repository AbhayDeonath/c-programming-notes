
# Transpose of a Matrix

## What is Matrix Transpose?

The transpose of a matrix is obtained by interchanging its rows and columns.

In simple words:
- The first row becomes the first column.
- The second row becomes the second column.
- The third row becomes the third column, and so on.

## Original Matrix

Consider the following 3×3 matrix:

```text
1  2  3
4  5  6
7  8  9
```

## Transpose of the Matrix

After interchanging the rows and columns, we get:

```text
1  4  7
2  5  8
3  6  9
```

## How Does It Work?

In a matrix, an element at position `arr[i][j]` moves to position `transpose[j][i]`.

Therefore, we interchange the row and column indices.

## Logic in C

1. Declare the original matrix and transpose matrix.
2. Take input for the original matrix.
3. Use nested loops to access each element.
4. Store each element at the interchanged position.
5. Print the original matrix.
6. Print the transpose matrix.

## C Program

```c
#include <stdio.h>

int main(void)
{
    int arr[3][3], transpose[3][3];

    // Take input for the original matrix.
    for (int i = 0; i < 3; i++)
    {
        for (int j = 0; j < 3; j++)
        {
            printf("Enter element [%d][%d]: ", i, j);
            scanf("%d", &arr[i][j]);
        }
    }

    // Interchange rows and columns.
    for (int i = 0; i < 3; i++)
    {
        for (int j = 0; j < 3; j++)
        {
            transpose[j][i] = arr[i][j];
        }
    }

    // Print the original matrix.
    printf("\nOriginal Matrix:\n");

    for (int i = 0; i < 3; i++)
    {
        for (int j = 0; j < 3; j++)
        {
            printf("%d ", arr[i][j]);
        }

        printf("\n");
    }

    // Print the transpose matrix.
    printf("\nTranspose Matrix:\n");

    for (int i = 0; i < 3; i++)
    {
        for (int j = 0; j < 3; j++)
        {
            printf("%d ", transpose[i][j]);
        }

        printf("\n");
    }

    return 0;
}
```

## Output

```text
Enter element [0][0]: 1
Enter element [0][1]: 2
Enter element [0][2]: 3
Enter element [1][0]: 4
Enter element [1][1]: 5
Enter element [1][2]: 6
Enter element [2][0]: 7
Enter element [2][1]: 8
Enter element [2][2]: 9

Original Matrix:
1 2 3
4 5 6
7 8 9

Transpose Matrix:
1 4 7
2 5 8
3 6 9
```

## Important Points

- Transpose interchanges rows and columns.
- `arr[i][j]` becomes `transpose[j][i]`.
- The number of rows and columns gets interchanged.
