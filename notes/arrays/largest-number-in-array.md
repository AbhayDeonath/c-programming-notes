# Largest Number in an Array

## What is it?

Finding the largest number in an array means identifying the element with the highest value among all the elements.

**Example:**

Array: `12, 45, 7, 89, 23`

Largest number: `89`

## How Does It Work?

We use a variable `largest` to store the largest element found so far.

1. Assume the first array element is the largest.
2. Traverse the array starting from the second element.
3. Compare each element with `largest`.
4. If the current element is greater, update `largest`.
5. After checking all elements, `largest` contains the highest value.

## Logic in C

Suppose the array is:

`12, 45, 7, 89, 23`

- Initially, `largest = 12`.
- Compare `45` with `12`. Update `largest = 45`.
- Compare `7` with `45`. No change.
- Compare `89` with `45`. Update `largest = 89`.
- Compare `23` with `89`. No change.

Final result: `89`

## C Program

```c
#include <stdio.h>

int main(void)
{
    int n;

    printf("Enter the number of elements: ");
    scanf("%d", &n);

    int arr[n];

    printf("Enter array elements: ");

    for (int i = 0; i < n; i++)
    {
        scanf("%d", &arr[i]);
    }

    int largest = arr[0];

    for (int i = 1; i <= n - 1; i++)
    {
        if (arr[i] > largest)
        {
            largest = arr[i];
        }
    }

    printf("Largest number = %d\n", largest);

    return 0;
}
```

## Output

```text
Enter the number of elements: 5
Enter array elements: 12 45 7 89 23

Largest number = 89
```

## Important Points

- Initialize `largest` with the first array element.
- Start the loop from `i = 1`.
- Compare each element with `largest`.
- Update `largest` whenever a greater element is found.
