
# Input and Print a Matrix

## What is a 2D Array?

A 2D array is an array that stores elements in rows and columns.

It is commonly used to represent a matrix in C.

For example, a matrix with 2 rows and 3 columns:

```text
1  2  3
4  5  6
```

Here:
- Number of rows = 2
- Number of columns = 3
- Total elements = 2 × 3 = 6

## Declaration of a 2D Array

We declare a 2D array by specifying the number of rows and columns.

### Syntax

```c
data_type array_name[rows][columns];
```

### Example

```c
int arr[2][3];
```

This declares an integer array with 2 rows and 3 columns.

## How Does It Work?

Each element of a 2D array is accessed using two indices:

`arr[row][column]`

For example:

- `arr[0][0]` represents the first row, first column.
- `arr[0][1]` represents the first row, second column.
- `arr[1][0]` represents the second row, first column.

Remember, array indexing starts from `0`.

## Input and Print a Matrix

We can use nested loops to take input and print the elements of a 2D array.

### Logic in C

1. Declare a 2D array with the required number of rows and columns.
2. Use two nested loops to take input for each element.
3. Use `scanf()` to store each input in its corresponding position.
4. Use another two nested loops to print the elements.
5. Use `printf("\n")` after each row to move to the next line.

### C Program

```c
#include <stdio.h>

int main(void)
{
    int arr[2][3];

    // Take input for each element.
    for (int i = 0; i < 2; i++)
    {
        for (int j = 0; j < 3; j++)
        {
            printf("Enter element [%d][%d]: ", i, j);
            scanf("%d", &arr[i][j]);
        }
    }

    // Print the matrix.
    printf("\nMatrix:\n");

    for (int i = 0; i < 2; i++)
    {
        for (int j = 0; j < 3; j++)
        {
            printf("%d ", arr[i][j]);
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

Matrix:
1 2 3
4 5 6
```

## Important Points

- A 2D array stores elements in rows and columns.
- The first index represents the row.
- The second index represents the column.
- Array indexing starts from `0`.
- Nested loops are used to input and print 2D arrays.
