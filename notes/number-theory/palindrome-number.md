
# Palindrome Number

## What is a Palindrome Number?

A palindrome number is a number that remains the same when its digits are reversed.

For example:

- `121` is a palindrome because its reverse is `121`.
- `123` is not a palindrome because its reverse is `321`.

## How Does It Work?

We reverse the original number and compare it with the original value.

- If both numbers are equal, it is a palindrome.
- If both numbers are different, it is not a palindrome.

## Logic in C

1. Store the original number in a separate variable.
2. Initialize `reverse = 0`.
3. Extract the last digit using `num % 10`.
4. Build the reversed number using `reverse * 10 + digit`.
5. Remove the last digit using `num / 10`.
6. Repeat until `num` becomes `0`.
7. Compare the reversed number with the original number.

## C Program

```c
#include <stdio.h>

int main(void)
{
    int num, original, digit, reverse = 0;

    printf("Enter a number: ");
    scanf("%d", &num);

    // Store the original number for comparison.
    original = num;

    // Reverse the number.
    while (num > 0)
    {
        digit = num % 10;
        reverse = reverse * 10 + digit;
        num = num / 10;
    }

    // Compare the original and reversed numbers.
    if (original == reverse)
    {
        printf("%d is a palindrome number.\n", original);
    }
    else
    {
        printf("%d is not a palindrome number.\n", original);
    }

    return 0;
}
```

## Output

**Example 1:**

```text
Enter a number: 121
121 is a palindrome number.
```

**Example 2:**

```text
Enter a number: 123
123 is not a palindrome number.
```

## Important Points

- Store the original number before reversing it.
- A palindrome number is equal to its reverse.
- Compare the original and reversed numbers.
