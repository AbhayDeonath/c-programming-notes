# Fibonacci Series

## What is Fibonacci Series?

Fibonacci Series is a sequence of numbers in which each number is the sum of the previous two numbers.

The series starts with 0 and 1.

**Example:**

0, 1, 1, 2, 3, 5, 8, 13, 21, 34

## How Does It Work?

- The first number is 0.
- The second number is 1.
- Every next number is calculated by adding the previous two numbers.

**Calculation:**

| Calculation | Result |
|---|---:|
| 0 + 1 | 1 |
| 1 + 1 | 2 |
| 1 + 2 | 3 |
| 2 + 3 | 5 |
| 3 + 5 | 8 |
| 5 + 8 | 13 |

## Logic in C

We use three variables:

- `first` – Stores the first number.
- `second` – Stores the second number.
- `next` – Stores the sum of the previous two numbers.

After calculating the next number, we update the variables:

1. Add `first` and `second`, and store the result in `next`.
2. Update `first` with the current value of `second`.
3. Update `second` with the value stored in `next`.

This process continues until the required number of terms is printed.

## C Program

```c
#include <stdio.h>

int main(void)
{
    int n;
    int first = 0, second = 1, next;

    printf("Enter the number of terms: ");
    scanf("%d", &n);

    for (int i = 1; i <= n; i++)
    {
        printf("%d ", first);

        next = first + second;
        first = second;
        second = next;
    }

    return 0;
}
```

## Output

```text
Enter the number of terms: 10

0 1 1 2 3 5 8 13 21 34
```

## Important Points

- Fibonacci Series starts with 0 and 1.
- Each new term is the sum of the previous two terms.
- We use three variables to generate the series.
- A `for` loop is used to generate the required number of terms.
- The loop runs exactly `n` times.
