
# Reverse a Number

## What is Reversing a Number?

Reversing a number means writing its digits in the opposite order.

For example:

- Original Number: `1234`
- Reversed Number: `4321`

## How Does It Work?

We can reverse a number using the modulus (`%`) and division (`/`) operators.

- `num % 10` extracts the last digit.
- `num / 10` removes the last digit.
- `reverse * 10 + digit` adds the extracted digit to the reversed number.

## Logic in C

1. Initialize `reverse = 0`.
2. Extract the last digit using `num % 10`.
3. Add the digit to `reverse`.
4. Remove the last digit using `num / 10`.
5. Repeat until `num` becomes `0`.

## C Program

```c
#include <stdio.h>

int main(void)
{
    int num, digit, reverse = 0;

    printf("Enter a number: ");
    scanf("%d", &num);

    // Extract digits and build the reversed number.
    while (num > 0)
    {
        digit = num % 10;
        reverse = reverse * 10 + digit;
        num = num / 10;
    }

    printf("Reversed number: %d\n", reverse);

    return 0;
}
```

## Output

```text
Enter a number: 1234
Reversed number: 4321
```

## Important Points

- `% 10` extracts the last digit.
- `/ 10` removes the last digit.
- `reverse * 10 + digit` builds the reversed number.
