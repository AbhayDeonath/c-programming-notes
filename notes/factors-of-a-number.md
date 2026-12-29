# Factors of a Number

## What are Factors?

Factors of a number are the numbers that divide it exactly, leaving no remainder.

For example, the factors of 12 are:

`1, 2, 3, 4, 6, 12`

## How Does It Work?

We can use the modulus operator (`%`) to check whether a number is divisible by another number.

- If `num % i == 0`, then `i` is a factor of `num`.
- If `num % i != 0`, then `i` is not a factor of `num`.

There are two ways to find the factors of a number.

## Method 1: Using a Single Loop

We check every number from `1` to `num`.

### Logic in C

1. Start a loop from `1` to `num`.
2. Check whether `num % i == 0`.
3. If the condition is true, print `i`.

### C Program

```c
#include <stdio.h>

int main(void)
{
    int num;

    printf("Enter a number: ");
    scanf("%d", &num);

    printf("Factors of %d: ", num);

    // Check every number from 1 to num.
    for (int i = 1; i <= num; i++)
    {
        // Check whether i divides num exactly.
        if (num % i == 0)
        {
            printf("%d ", i);
        }
    }

    return 0;
}
```

### Output

```text
Enter a number: 12
Factors of 12: 1 2 3 4 6 12
```

### Time Complexity

`O(n)`

The loop checks every number from `1` to `n`.

## Method 2: Using Factor Pairs (Optimized)

We know that factors of a number occur in pairs.

For example, the factor pairs of `36` are:

- `1 × 36`
- `2 × 18`
- `3 × 12`
- `4 × 9`
- `6 × 6`

One factor in each pair is less than or equal to the square root of the number, while the other is greater than or equal to it.

Therefore, we only need to check numbers up to the square root of `num`.

### Logic in C

1. Calculate the square root of `num` and store it in `limit`.
2. Use the first loop to find and print factors from `1` to `limit`.
3. Use the second loop to find the corresponding larger factors.
4. Print the larger factors in ascending order.
5. Avoid printing the square root twice when the number is a perfect square.

### C Program

```c
#include <stdio.h>
#include <math.h>

int main(void)
{
    int num;

    printf("Enter a number: ");
    scanf("%d", &num);

    printf("Factors of %d: ", num);

    // Calculate the square root of the number.
    int limit = sqrt(num);

    // Print factors from 1 up to the square root.
    for (int i = 1; i <= limit; i++)
    {
        // Check whether i divides num exactly.
        if (num % i == 0)
        {
            printf("%d ", i);
        }
    }

    // Print the corresponding larger factors in ascending order.
    for (int i = limit; i >= 1; i--)
    {
        // Avoid printing the square root twice for perfect squares.
        if (num % i == 0 && i != num / i)
        {
            printf("%d ", num / i);
        }
    }

    return 0;
}
```

### Output

```text
Enter a number: 36
Factors of 36: 1 2 3 4 6 9 12 18 36
```

### Time Complexity

`O(√n)`

Both loops check only up to the square root of the number, making this method more efficient than Method 1.

## Important Points

- The modulus operator (`%`) checks divisibility.
- Every factor of a number has a corresponding factor pair.
- Method 1 has `O(n)` time complexity.
- Method 2 has `O(√n)` time complexity.
