# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
## 9. Implementation of recursion.
## 10. Implementation of programs using pointer arithmetic.
# Ex.No:21
  Implement a C program to demonstrate call by value and call by reference by swapping two integers using separate functions.
# Date : 24/11/2026
# Aim:
 To implement a C program that illustrates the difference between call by value and call by reference by swapping two integer variables using two separate functions.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare two functions:
  - `swapv(int, int)` for swapping using call by value  
  - `swapr(int *, int *)` for swapping using call by reference
### Step 4: 
  In the `main()` function, declare two integer variables `a` and `b` and initialize them with values (e.g., 10 and 20).
### Step 5: 
  Print the values of `a` and `b` before calling `swapv()`.
### Step 6: 
  Call the function `swapv(a, b)` and print the values of `a` and `b` after the function call to show that call by value does not change the original values.
### Step 7: 
  Print the values of `a` and `b` before calling `swapr()`.
### Step 8: 
  Call the function `swapr(&a, &b)` using the addresses of `a` and `b`.
### Step 9: 
  Print the values of `a` and `b` after the `swapr()` function call to show that call by reference successfully swaps the original values.
### Step 10: 
  Inside `swapv(x, y)` function:
  - **Step 10.1:** Swap the values of `x` and `y` using a temporary variable.  
  - **Step 10.2:** Print the swapped values (formal parameters).
### Step 11: 
  Inside `swapr(*x, *y)` function:
  - **Step 11.1:** Swap the values pointed to by `x` and `y`.  
  - **Step 11.2:** Print the swapped values (affects actual parameters).
### Step 12: 
  Stop
# Program:
#include <stdio.h>

// Call by value: swaps local copies only (caller's variables remain unchanged)
void swapByValue(int a, int b) {
    int temp = a;
    a = b;
    b = temp;
}

// Call by reference (simulated in C with pointers): swaps values in caller's memory
void swapByReference(int *a, int *b) {
    if (a == NULL || b == NULL) {
        return;
    }
    int temp = *a;
    *a = *b;
    *b = temp;
}

int main(void) {
    int x, y;

    printf("Enter two integers: ");
    if (scanf("%d %d", &x, &y) != 2) {
        printf("Invalid input.\n");
        return 1;
    }

    printf("\nInitial values: x = %d, y = %d\n", x, y);

    swapByValue(x, y);
    printf("After swapByValue(x, y):     x = %d, y = %d\n", x, y);

    swapByReference(&x, &y);
    printf("After swapByReference(&x, &y): x = %d, y = %d\n", x, y);

    return 0;
}
# Output:
<img width="588" height="174" alt="Screenshot 2026-12-20 142426" src="https://github.com/user-attachments/assets/0d6aeead-ba89-435f-961b-4b2356c7f4fc" />

# Result: 
  Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
# Ex.No:22
  Implement a C program to generate the Fibonacci series using a recursive function. The program should accept a positive integer n and display the first n terms of the Fibonacci sequence.
# Date : 24/11/2026
# Aim:
  To implement a C program that uses a recursive function to generate and display the Fibonacci series for a given number of terms.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare a recursive function `fibo(int x)` that returns the Fibonacci number at position `x`.  
### Step 4:
  In the `main()` function, declare variables `n` and `i`.  
### Step 5:
  Prompt the user to enter a positive integer `n`.  
### Step 6:
  Read the value of `n`.  
### Step 7:
  Display a message indicating that the Fibonacci series of `n` terms will be printed.  
### Step 8:
  Use a `for` loop from `i = 0` to `i < n` to:  
  - **Step 8.1:** Call the recursive function `fibo(i)`  
  - **Step 8.2:** Print the returned Fibonacci value  
### Step 9:
 Define the recursive function `fibo(x)` as follows:  
 - **Step 9.1:** If `x == 0` or `x == 1`, return `x`.  
 - **Step 9.2:** Otherwise, return `fibo(x - 1) + fibo(x - 2)`.  
### Step 10:
  Stop
# Program:
#include <stdio.h>

// Recursive function returning the k-th Fibonacci term (0-indexed: 0, 1, 1, 2, 3, ...)
unsigned long long fibonacci(int k) {
    if (k <= 0) {
        return 0ULL;
    }
    if (k == 1) {
        return 1ULL;
    }
    return fibonacci(k - 1) + fibonacci(k - 2);
}

int main(void) {
    int n;

    printf("Enter the number of terms (n): ");
    if (scanf("%d", &n) != 1 || n <= 0) {
        printf("Invalid input. Please enter a positive integer.\n");
        return 1;
    }

    printf("Fibonacci series (%d terms): ", n);
    for (int i = 0; i < n; i++) {
        printf("%llu%s", fibonacci(i), (i + 1 < n) ? ", " : "");
    }
    printf("\n");

    return 0;
}
# Output:
<img width="400" height="70" alt="Screenshot 2026-12-20 142617" src="https://github.com/user-attachments/assets/cd6eac52-69d0-4e15-a243-cb500fa77ba3" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
# Ex.No:23
   Implement a C program to demonstrate recursion by printing a sequence of even or odd numbers from a given lower limit to an upper limit, with each recursive call progressing by 2.
# Date : 
# Aim:
  To implement a C program that uses a recursive function to print even or odd numbers in a specified range based on the starting value provided by the user.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>. 
### Step 3:
  Declare a recursive function `printEvenOdd(int cur, int limit)` to print numbers from `cur` to `limit` with a step of 2.
### Step 4:
  In the `main()` function, declare two integer variables: `lowerLimit` and `upperLimit`.
### Step 5:
  Prompt the user to enter the lower limit of the range.
### Step 6:
  Read and store the lower limit.
### Step 7:
  Prompt the user to enter the upper limit of the range.
### Step 8:
  Read and store the upper limit.
### Step 9:
  Display a message indicating that the even/odd numbers in the given range will be printed.
### Step 10:
  Call the recursive function `printEvenOdd(lowerLimit, upperLimit)`.
### Step 11:
  Inside the function `printEvenOdd(cur, limit)`:
  - **Step 11.1:** If `cur > limit`, terminate the recursion.  
  - **Step 11.2:** If `cur == limit`, print the value without a trailing comma.  
  - **Step 11.3:** Otherwise, print the current value followed by a comma.  
  - **Step 11.4:** Recursively call `printEvenOdd(cur + 2, limit)` to print the next number.
### Step 12:
  Stop
# Program:24/11/2026
#include <stdio.h>

// Recursively prints even or odd numbers from current up to upper, stepping by 2
void printParityRange(int current, int upper, int parity) {
    if (current > upper) {
        return;
    }

    if ((current % 2) == parity) {
        printf("%d ", current);
        printParityRange(current + 2, upper, parity);
    } else {
        // Align to the first matching parity inside [current, upper]
        printParityRange(current + 1, upper, parity);
    }
}

int main(void) {
    int lower, upper, choice;

    printf("Enter lower and upper limits: ");
    if (scanf("%d %d", &lower, &upper) != 2) {
        printf("Invalid input.\n");
        return 1;
    }

    printf("1. Even numbers\n");
    printf("2. Odd numbers\n");
    printf("Choose (1 or 2): ");
    if (scanf("%d", &choice) != 1 || (choice != 1 && choice != 2)) {
        printf("Invalid choice.\n");
        return 1;
    }

    int parity = (choice == 1) ? 0 : 1;

    if (lower > upper) {
        printf("Lower limit must not exceed upper limit.\n");
        return 1;
    }

    printf("%s numbers in [%d, %d]: ",
           (parity == 0) ? "Even" : "Odd", lower, upper);
    printParityRange(lower, upper, parity);
    printf("\n");

    return 0;
}
# Output:
<img width="383" height="151" alt="Screenshot 2026-12-20 142806" src="https://github.com/user-attachments/assets/4d4254e8-55ce-4f27-a1fd-acff5266c5a7" />


# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
# Ex.No:24
   Implement a C program that dynamically allocates memory using calloc(), accepts integer inputs from the user, computes their sum, and prints the sum.
# Date : 24/11/2026
# Aim:
  To implement a C program that dynamically allocates memory for an array of integers using calloc(), accepts elements from the user, computes their sum, and displays the sum.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>. 
### Step 3:
  a. Declare a pointer `ptr` to `int`.  
  b. Declare integers `n`, `i`, and `sum` (initialize `sum = 0`).
### Step 4:
  Read the integer `n` from the user (the number of integers to be stored).
### Step 5:
  Use the `calloc()` function to allocate memory for `n` integers:  
  `ptr = calloc(n, sizeof(int))`
### Step 6:
  If `ptr` is not `NULL`, continue to the next step; otherwise, memory allocation failed (the program exits).
### Step 7:
  For each `i` from `0` to `n - 1`:  
  a. Read an integer from the user.  
  b. Store it at memory location `ptr + i`.
### Step 8:
  For each `i` from `0` to `n - 1`:  
  a. Access the value stored at `ptr + i`.  
  b. Add it to `sum`.
### Step 9:
  Print the value of `sum`.
### Step 10:
  Call `free(ptr);` to release the memory allocated by `calloc()`.
### Step 11:
  Stop
# Program:
#include <stdio.h>
#include <stdlib.h>

// Computes the sum of n elements in arr
long long computeSum(const int *arr, size_t n) {
    long long sum = 0;
    for (size_t i = 0; i < n; i++) {
        sum += arr[i];
    }
    return sum;
}

int main(void) {
    int n;

    printf("Enter number of elements: ");
    if (scanf("%d", &n) != 1 || n <= 0) {
        printf("Invalid input. Please enter a positive integer.\n");
        return 1;
    }

    size_t count = (size_t)n;
    int *arr = (int *)calloc(count, sizeof(*arr));
    if (arr == NULL) {
        printf("Memory allocation failed.\n");
        return 1;
    }

    printf("Enter %d integers:\n", n);
    for (size_t i = 0; i < count; i++) {
        if (scanf("%d", &arr[i]) != 1) {
            printf("Invalid input at element %zu.\n", i + 1);
            free(arr);
            return 1;
        }
    }

    long long total = computeSum(arr, count);
    printf("Sum: %lld\n", total);

    free(arr);
    arr = NULL;

    return 0;
}
# Output:
<img width="298" height="93" alt="Screenshot 2026-12-20 143011" src="https://github.com/user-attachments/assets/d312b813-7988-4668-905a-e94d4e0316b8" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
# Ex.No:25
   Implement a C program that reads a set of integers into an array and displays the array elements using a user-defined function.
# Date : 24/11/2026
# Aim:
  To implement a C program that reads integers into an array and displays the elements using a user-defined function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>. 
### Step 3:
  Declare the function prototype: `void displayArray(int *arr, int size);`
### Step 4:
  In the `main()` function, declare an integer array of size 5 and a loop variable.
### Step 5:
  Prompt the user to enter the required number of integers.
### Step 6:
  Read the integers from the user and store them in the array using a loop.
### Step 7:
  Call the `displayArray` function, passing the array and its size as arguments.
### Step 8:
  Define the function `displayArray(int *arr, int size)` to print the array elements:  
  - Loop through the array using either pointer arithmetic (`*(arr + i)`) or array indexing (`arr[i]`).  
  - Print each element.
### Step 9:
  Return to the `main()` function after displaying the array.
### Step 10:
  Stop
# Program:
#include <stdio.h>

#define MAX_SIZE 100

// User-defined function to display array elements
void displayArray(const int arr[], size_t n) {
    printf("Array elements: ");
    for (size_t i = 0; i < n; i++) {
        printf("%d%s", arr[i], (i + 1 < n) ? " " : "");
    }
    printf("\n");
}

int main(void) {
    int n;
    int arr[MAX_SIZE];

    printf("Enter number of elements (1 to %d): ", MAX_SIZE);
    if (scanf("%d", &n) != 1 || n <= 0 || n > MAX_SIZE) {
        printf("Invalid array size.\n");
        return 1;
    }

    size_t count = (size_t)n;
    printf("Enter %zu integers:\n", count);
    for (size_t i = 0; i < count; i++) {
        if (scanf("%d", &arr[i]) != 1) {
            printf("Invalid input at element %zu.\n", i + 1);
            return 1;
        }
    }

    displayArray(arr, count);

    return 0;
}
# Output:
<img width="454" height="134" alt="Screenshot 2026-12-20 143304" src="https://github.com/user-attachments/assets/8301df0a-3a6b-49e3-90ae-204979445c49" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.
