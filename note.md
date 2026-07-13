# 🎯 ISTCL Assistant Programmer — Complete Coding Guide

> এই guide-টা Assistant Programmer পরীক্ষার Coding + Viva-এর জন্য।
> প্রতিটা Problem-এ থাকবে: **Problem → Logic → Dry Run → Clean C Code (Function-based) → Time Complexity → Viva → Common Mistake**
> Code গুলো এমনভাবে লেখা যেন Interview Board দেখলে মনে হয় একজন Assistant Programmer লিখেছে — Clean, Semantic Variable Name, Function-based, সহজ Logic।

---

<a id="index"></a>

## 📖 Summary / Index — এখানে click করো

| #   | Section           | কী আছে                                           | Link                     |
| --- | ----------------- | ------------------------------------------------ | ------------------------ |
| 🟦  | **C Programming** | Basic → File Handling (10 Day, 40+ Problem)      | [[#🟦 PART A : C PROGRAMMING\|👉 যাও]] |
| 🟩  | **SQL / DBMS**    | DDL, DML, JOIN, Normalization, ACID (5 Day)      | [[#🟩 PART B : SQL / DBMS\|👉 যাও]]      |
| 🐧  | **Linux**         | Command, Permission, Process, Text/Search + Viva | [[#🐧 PART C : LINUX\|👉 যাও]]         |
| 🟪  | **OOP**           | 4 Pillar, Class/Object, Overload/Override + MCQ  | [[#🟪 PART D : OOP (Object Oriented Programming)\|👉 যাও]]           |
| 🌐  | **Networking**    | OSI, TCP/IP, IP, TCP vs UDP, Protocol + MCQ      | [[#🌐 PART E : NETWORKING\|👉 যাও]]    |

> 💡 উপরের **👉 যাও** link-এ click করলে সরাসরি ঐ section-এ চলে যাবে।

> 🗓️ **মনে রাখো:** MCQ ও লিখিত পরীক্ষা **শেষ**। এখন **Aptitude Test (১১ জুলাই ২০২৬)** — practical coding + viva-তে বুঝিয়ে বলার প্রস্তুতি নাও।

---
---

<a id="c-programming"></a>

# 🟦 PART A : C PROGRAMMING

## 📌 10 Day Plan

| Day | Topic |
|-----|-------|
| **Day 1** | Basic Programming |
| **Day 2** | Number Problems |
| **Day 3** | Pattern Printing |
| **Day 4** | Array |
| **Day 5** | Sorting & Searching |
| **Day 6** | String |
| **Day 7** | Function + Recursion |
| **Day 8** | Pointer |
| **Day 9** | Structure |
| **Day 10** | File Handling |

---
---

# 🟢 Day 1 : Basic Programming

---

## Problem 1 : Even or Odd ⭐⭐⭐

### Problem
একটি সংখ্যা জোড় (Even) নাকি বিজোড় (Odd) নির্ণয় কর।

### Example
```
Input:  15
Output: Odd
```

### Logic
জোড় সংখ্যাকে ২ দিয়ে ভাগ করলে ভাগশেষ ০ হয়।
```
8 % 2 = 0  → Even
7 % 2 = 1  → Odd
```

### Dry Run
```
number = 12
12 % 2 = 0
Output = Even
```

### Code
```c
#include <stdio.h>

void checkEvenOdd(int number)
{
    if (number % 2 == 0)
        printf("Even");
    else
        printf("Odd");
}

int main()
{
    int number;
    scanf("%d", &number);

    checkEvenOdd(number);
    return 0;
}
```

### Time Complexity
`O(1)`

### Viva
**Q:** `%` কী?
**Ans:** Modulus Operator — ভাগশেষ (remainder) বের করে।

### Common Mistake
❌ `number / 2 == 0` লিখলে ভুল হবে (ওটা quotient, remainder নয়)।

---

## Problem 2 : Largest of Three Numbers ⭐⭐⭐

### Problem
তিনটি সংখ্যার মধ্যে সবচেয়ে বড়টি বের কর।

### Example
```
Input:  10 45 25
Output: 45
```

### Logic
প্রথম সংখ্যাকে largest ধরি, তারপর বাকি দুইটার সাথে compare করি।
```
largest = first
if(second > largest) largest = second
if(third  > largest) largest = third
```

### Dry Run
```
first=10 second=45 third=25
largest=10
45>10 → largest=45
25>45 ❌
Output = 45
```

### Code
```c
#include <stdio.h>

int findLargest(int firstNumber, int secondNumber, int thirdNumber)
{
    int largest = firstNumber;

    if (secondNumber > largest)
        largest = secondNumber;

    if (thirdNumber > largest)
        largest = thirdNumber;

    return largest;
}

int main()
{
    int firstNumber, secondNumber, thirdNumber;
    scanf("%d%d%d", &firstNumber, &secondNumber, &thirdNumber);

    printf("%d", findLargest(firstNumber, secondNumber, thirdNumber));
    return 0;
}
```

### Time Complexity
`O(1)`

### Viva
**Q:** কেন `largest = firstNumber` দিয়ে শুরু করি?
**Ans:** Compare শুরু করার জন্য একটা initial value দরকার, তাই প্রথম সংখ্যাকে largest ধরে নিই।

### Common Mistake
❌ largest = 0 ধরলে negative number-এর ক্ষেত্রে ভুল উত্তর আসবে।

---

## Problem 3 : Factorial ⭐⭐⭐⭐

### Problem
একটি সংখ্যার Factorial বের কর।

### Example
```
Input:  5
Output: 120
```

### Logic
```
5! = 1×2×3×4×5 = 120
```

### Dry Run
```
factorial = 1
1×1 = 1
1×2 = 2
2×3 = 6
6×4 = 24
24×5 = 120
```

### Code
```c
#include <stdio.h>

long long calculateFactorial(int number)
{
    long long factorial = 1;

    for (int value = 1; value <= number; value++)
    {
        factorial *= value;
    }

    return factorial;
}

int main()
{
    int number;
    scanf("%d", &number);

    printf("%lld", calculateFactorial(number));
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** `long long` কেন ব্যবহার করি?
**Ans:** বড় Factorial-এর জন্য `int` Overflow করতে পারে, তাই `long long`।

### Common Mistake
❌ `factorial = 0` দিয়ে শুরু করলে গুণফল সবসময় 0 আসবে (শুরু করতে হবে 1 দিয়ে)।

---

## Problem 4 : Prime Number ⭐⭐⭐⭐⭐

### Problem
একটি সংখ্যা Prime নাকি Not Prime নির্ণয় কর।

### Example
```
Input:  17
Output: Prime
```

### Logic
২ থেকে √n পর্যন্ত check করলেই যথেষ্ট। যদি Divide হয় → Not Prime, নাহলে Prime।

### Dry Run
```
number = 13
divisor=2 → 13%2 != 0
divisor=3 → 3*3=9 <=13, 13%3 != 0
divisor=4 → 4*4=16 > 13 → loop শেষ
Prime
```

### Code
```c
#include <stdio.h>

int isPrime(int number)
{
    if (number <= 1)
        return 0;

    for (int divisor = 2; divisor * divisor <= number; divisor++)
    {
        if (number % divisor == 0)
            return 0;
    }

    return 1;
}

int main()
{
    int number;
    scanf("%d", &number);

    if (isPrime(number))
        printf("Prime");
    else
        printf("Not Prime");

    return 0;
}
```

### Time Complexity
`O(√n)`

### Viva
**Q:** `divisor * divisor <= number` কেন?
**Ans:** √n পর্যন্ত divisor check করলেই যথেষ্ট। এর বেশি গেলে অপ্রয়োজনীয় কাজ হয়।

### Common Mistake
❌ `for(i=2; i<number; i++)` — এটা ঠিক হলেও Slow (`O(n)`)।

---

## Problem 5 : Fibonacci Series ⭐⭐⭐⭐⭐

### Problem
প্রথম n টি Fibonacci সংখ্যা print কর।

### Example
```
Input:  7
Output: 0 1 1 2 3 5 8
```

### Logic
```
First = 0, Second = 1
Next = First + Second
তারপর First = Second, Second = Next
```

### Dry Run
| First | Second | Next |
|-------|--------|------|
| 0 | 1 | 1 |
| 1 | 1 | 2 |
| 1 | 2 | 3 |
| 2 | 3 | 5 |
| 3 | 5 | 8 |

### Code
```c
#include <stdio.h>

void printFibonacci(int terms)
{
    int first = 0;
    int second = 1;

    for (int count = 1; count <= terms; count++)
    {
        printf("%d ", first);

        int next = first + second;
        first = second;
        second = next;
    }
}

int main()
{
    int terms;
    scanf("%d", &terms);

    printFibonacci(terms);
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** Fibonacci কী?
**Ans:** এমন একটি Series যেখানে প্রতিটি সংখ্যা আগের দুইটি সংখ্যার যোগফল। উদাহরণ: `0 1 1 2 3 5 8 13 ...`

### Common Mistake
❌ প্রতিবার `first, second` update করতে ভুলে গেলে ভুল series আসবে।

---

### 🎯 Day-1 Homework
1. Positive / Negative / Zero → Input: `-25` → Output: `Negative`
2. Reverse Number → Input: `12345` → Output: `54321`
3. Sum of Digits → Input: `5678` → Output: `26`
4. Palindrome Number → Input: `1221` → Output: `Palindrome`
5. Armstrong Number → Input: `153` → Output: `Armstrong`

---
---

# 🟢 Day 2 : Number Problems

---

## Problem 1 : Reverse Number ⭐⭐⭐⭐

### Problem
একটি সংখ্যা Reverse কর।

### Example
```
Input:  12345
Output: 54321
```

### Logic
প্রতিবার শেষ digit বের করব।
```
digit   = number % 10;
reverse = reverse * 10 + digit;
number  = number / 10;
```

### Dry Run
| number | digit | reverse |
|--------|-------|---------|
| 1234 | 4 | 4 |
| 123 | 3 | 43 |
| 12 | 2 | 432 |
| 1 | 1 | 4321 |

### Code
```c
#include <stdio.h>

int reverseNumber(int number)
{
    int reversedNumber = 0;

    while (number > 0)
    {
        int digit = number % 10;
        reversedNumber = reversedNumber * 10 + digit;
        number = number / 10;
    }

    return reversedNumber;
}

int main()
{
    int number;
    scanf("%d", &number);

    printf("%d", reverseNumber(number));
    return 0;
}
```

### Time Complexity
`O(log₁₀ n)` (digit সংখ্যার সমান step)

### Viva
**Q:** `% 10` কেন? **Ans:** শেষ digit বের করার জন্য।
**Q:** `/ 10` কেন? **Ans:** শেষ digit বাদ দেওয়ার জন্য।

### Common Mistake
❌ Negative number handle করে না — দরকার হলে sign আলাদা রাখতে হবে।

---

## Problem 2 : Sum of Digits ⭐⭐⭐

### Problem
একটি সংখ্যার সব digit-এর যোগফল বের কর।

### Example
```
Input:  4567
Output: 22
```

### Logic
প্রতিবার শেষ digit বের করে Sum-এর সাথে যোগ করব।

### Dry Run
| Number | Digit | Sum |
|--------|-------|-----|
| 4567 | 7 | 7 |
| 456 | 6 | 13 |
| 45 | 5 | 18 |
| 4 | 4 | 22 |

### Code
```c
#include <stdio.h>

int calculateDigitSum(int number)
{
    int sum = 0;

    while (number > 0)
    {
        sum += number % 10;
        number /= 10;
    }

    return sum;
}

int main()
{
    int number;
    scanf("%d", &number);

    printf("%d", calculateDigitSum(number));
    return 0;
}
```

### Time Complexity
`O(log₁₀ n)`

### Viva
**Q:** Loop কখন শেষ হবে?
**Ans:** যখন number = 0 হবে।

### Common Mistake
❌ `sum = number % 10;` (`=` দিলে যোগ হবে না, শুধু শেষ digit থাকবে — লাগবে `+=`)।

---

## Problem 3 : Palindrome Number ⭐⭐⭐⭐

### Problem
সংখ্যাটি Palindrome কিনা check কর।

### Example
```
Input:  1221
Output: Palindrome
```

### Logic
Number reverse করো, তারপর original-এর সাথে compare করো।

### Code
```c
#include <stdio.h>

int reverseNumber(int number)
{
    int reversedNumber = 0;

    while (number > 0)
    {
        reversedNumber = reversedNumber * 10 + number % 10;
        number /= 10;
    }

    return reversedNumber;
}

int isPalindrome(int number)
{
    return number == reverseNumber(number);
}

int main()
{
    int number;
    scanf("%d", &number);

    if (isPalindrome(number))
        printf("Palindrome");
    else
        printf("Not Palindrome");

    return 0;
}
```

### Time Complexity
`O(log₁₀ n)`

### Viva
**Q:** Palindrome Number কী?
**Ans:** Reverse করার পর যদি সংখ্যাটি একই থাকে, তাহলে সেটি Palindrome।

### Common Mistake
❌ Negative number সবসময় Not Palindrome (কারণ reverse ধনাত্মক হবে)।

---

## Problem 4 : GCD (Greatest Common Divisor) ⭐⭐⭐⭐⭐

### Problem
দুইটি সংখ্যার GCD বের কর।

### Example
```
Input:  24 36
Output: 12
```

### Best Logic (Euclidean Algorithm)
যতক্ষণ না দ্বিতীয় সংখ্যা 0 হচ্ছে:
```
remainder = first % second
first  = second
second = remainder
```

### Dry Run
| First | Second | Remainder |
|-------|--------|-----------|
| 24 | 36 | 24 |
| 36 | 24 | 12 |
| 24 | 12 | 0 |

**GCD = 12**

### Code
```c
#include <stdio.h>

int findGCD(int firstNumber, int secondNumber)
{
    while (secondNumber != 0)
    {
        int remainder = firstNumber % secondNumber;
        firstNumber = secondNumber;
        secondNumber = remainder;
    }

    return firstNumber;
}

int main()
{
    int firstNumber, secondNumber;
    scanf("%d %d", &firstNumber, &secondNumber);

    printf("%d", findGCD(firstNumber, secondNumber));
    return 0;
}
```

### Time Complexity
`O(log(min(a, b)))`

### Viva
**Q:** GCD কী?
**Ans:** দুইটি সংখ্যাকে নিঃশেষে ভাগ করতে পারে এমন সবচেয়ে বড় সংখ্যা।

### Common Mistake
❌ Loop condition `while(second > 0)` না দিয়ে ভুল condition দিলে infinite loop হতে পারে।

---

## Problem 5 : LCM ⭐⭐⭐⭐

### Problem
দুইটি সংখ্যার LCM বের কর।

### Example
```
Input:  12 18
Output: 36
```

### Logic
```
LCM = (First × Second) / GCD
```

### Code
```c
#include <stdio.h>

int findGCD(int firstNumber, int secondNumber)
{
    while (secondNumber != 0)
    {
        int remainder = firstNumber % secondNumber;
        firstNumber = secondNumber;
        secondNumber = remainder;
    }
    return firstNumber;
}

int findLCM(int firstNumber, int secondNumber)
{
    return (firstNumber / findGCD(firstNumber, secondNumber)) * secondNumber;
}

int main()
{
    int firstNumber, secondNumber;
    scanf("%d %d", &firstNumber, &secondNumber);

    printf("%d", findLCM(firstNumber, secondNumber));
    return 0;
}
```

> 💡 Note: `(first / gcd) * second` লিখলে বড় সংখ্যায় Overflow কম হয় `(first * second) / gcd`-এর তুলনায়।

### Time Complexity
`O(log(min(a, b)))`

### Viva
**Q:** LCM বের করার সবচেয়ে সহজ Formula কী?
**Ans:** `LCM = (a × b) / GCD`

### Common Mistake
❌ `(first * second)` বড় input-এ int overflow করতে পারে।

---

### 🎯 Day-2 Practice
1. Count Digits → `987654` → `6`
2. Decimal to Binary → `13` → `1101`
3. Perfect Number → `28` → `Perfect Number`
4. Strong Number → `145` → `Strong Number`
5. Armstrong Number → `153` → `Armstrong Number`

---
---

# 🟢 Day 3 : Pattern Printing

> Pattern-এ মূল কথা: **বাইরের loop = row, ভিতরের loop = column।** কীভাবে "ভাবতে" হয় সেটাই আসল।

---

## Problem 1 : Right Triangle Star ⭐⭐⭐

### Example
```
Input: 5
Output:
*
* *
* * *
* * * *
* * * * *
```

### Logic
Row `i`-তে `i` টা star।

### Code
```c
#include <stdio.h>

void printRightTriangle(int rows)
{
    for (int row = 1; row <= rows; row++)
    {
        for (int column = 1; column <= row; column++)
            printf("* ");
        printf("\n");
    }
}

int main()
{
    int rows;
    scanf("%d", &rows);

    printRightTriangle(rows);
    return 0;
}
```

### Time Complexity
`O(n²)`

### Viva
**Q:** ভিতরের loop `column <= row` কেন?
**Ans:** প্রতিটা row-তে row-সংখ্যক star লাগবে বলে।

---

## Problem 2 : Number Triangle ⭐⭐⭐

### Example
```
Input: 4
Output:
1
1 2
1 2 3
1 2 3 4
```

### Code
```c
#include <stdio.h>

void printNumberTriangle(int rows)
{
    for (int row = 1; row <= rows; row++)
    {
        for (int column = 1; column <= row; column++)
            printf("%d ", column);
        printf("\n");
    }
}

int main()
{
    int rows;
    scanf("%d", &rows);

    printNumberTriangle(rows);
    return 0;
}
```

### Time Complexity
`O(n²)`

### Viva
**Q:** Star-এর জায়গায় number আনতে কী পরিবর্তন করলাম?
**Ans:** `printf("* ")`-এর জায়গায় `printf("%d ", column)`।

---

## Problem 3 : Pyramid Pattern ⭐⭐⭐⭐

### Example
```
Input: 4
Output:
   *
  * *
 * * *
* * * *
```

### Logic
প্রতি row-তে আগে space, তারপর star।
```
space = rows - row
star  = row
```

### Code
```c
#include <stdio.h>

void printPyramid(int rows)
{
    for (int row = 1; row <= rows; row++)
    {
        for (int space = 1; space <= rows - row; space++)
            printf(" ");

        for (int star = 1; star <= row; star++)
            printf("* ");

        printf("\n");
    }
}

int main()
{
    int rows;
    scanf("%d", &rows);

    printPyramid(rows);
    return 0;
}
```

### Time Complexity
`O(n²)`

### Viva
**Q:** Pyramid-এ space কেন দরকার?
**Ans:** Star গুলোকে মাঝ বরাবর (center align) আনতে।

---

## Problem 4 : Inverted Triangle ⭐⭐⭐

### Example
```
Input: 5
Output:
* * * * *
* * * *
* * *
* *
*
```

### Code
```c
#include <stdio.h>

void printInvertedTriangle(int rows)
{
    for (int row = rows; row >= 1; row--)
    {
        for (int column = 1; column <= row; column++)
            printf("* ");
        printf("\n");
    }
}

int main()
{
    int rows;
    scanf("%d", &rows);

    printInvertedTriangle(rows);
    return 0;
}
```

### Time Complexity
`O(n²)`

### Viva
**Q:** উল্টো করতে কী করলাম?
**Ans:** বাইরের loop `rows` থেকে `1` পর্যন্ত (decreasing) চালালাম।

---

## Problem 5 : Floyd's Triangle (Continuous Number) ⭐⭐⭐⭐

### Example
```
Input: 4
Output:
1
2 3
4 5 6
7 8 9 10
```

### Logic
একটা `number` variable 1 থেকে শুরু করে প্রতিবার print-এর পর ++।

### Code
```c
#include <stdio.h>

void printFloydTriangle(int rows)
{
    int number = 1;

    for (int row = 1; row <= rows; row++)
    {
        for (int column = 1; column <= row; column++)
        {
            printf("%d ", number);
            number++;
        }
        printf("\n");
    }
}

int main()
{
    int rows;
    scanf("%d", &rows);

    printFloydTriangle(rows);
    return 0;
}
```

### Time Complexity
`O(n²)`

### Viva
**Q:** `number` variable কোথায় declare করলাম আর কেন?
**Ans:** Loop-এর বাইরে — যাতে প্রতিটা row-তে continue করে বাড়ে, reset না হয়।

---
---

# 🟢 Day 4 : Array

---

## Problem 1 : Sum & Average of Array ⭐⭐⭐

### Example
```
Input:  5
        10 20 30 40 50
Output: Sum = 150, Average = 30
```

### Code
```c
#include <stdio.h>

int calculateSum(int values[], int size)
{
    int sum = 0;
    for (int index = 0; index < size; index++)
        sum += values[index];
    return sum;
}

int main()
{
    int size;
    scanf("%d", &size);

    int values[100];
    for (int index = 0; index < size; index++)
        scanf("%d", &values[index]);

    int sum = calculateSum(values, size);
    printf("Sum = %d, Average = %d", sum, sum / size);
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** Array function-এ pass করলে size আলাদা পাঠাতে হয় কেন?
**Ans:** Array function-এ গেলে pointer-এ পরিণত হয়, তাই ভিতরে length জানা যায় না।

---

## Problem 2 : Maximum & Minimum ⭐⭐⭐⭐

### Example
```
Input:  5
        12 5 89 33 7
Output: Max = 89, Min = 5
```

### Code
```c
#include <stdio.h>

int findMaximum(int values[], int size)
{
    int maximum = values[0];
    for (int index = 1; index < size; index++)
        if (values[index] > maximum)
            maximum = values[index];
    return maximum;
}

int findMinimum(int values[], int size)
{
    int minimum = values[0];
    for (int index = 1; index < size; index++)
        if (values[index] < minimum)
            minimum = values[index];
    return minimum;
}

int main()
{
    int size;
    scanf("%d", &size);

    int values[100];
    for (int index = 0; index < size; index++)
        scanf("%d", &values[index]);

    printf("Max = %d, Min = %d", findMaximum(values, size), findMinimum(values, size));
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** `maximum = values[0]` দিয়ে শুরু করি কেন?
**Ans:** Compare-এর জন্য array-র প্রথম element-কে initial ধরে নিই।

### Common Mistake
❌ `maximum = 0` ধরলে সব negative array-তে ভুল উত্তর।

---

## Problem 3 : Reverse an Array ⭐⭐⭐

### Example
```
Input:  5
        1 2 3 4 5
Output: 5 4 3 2 1
```

### Logic
দুই দিক থেকে (start, end) swap করব — মাঝখানে মিলে গেলে থামব।

### Code
```c
#include <stdio.h>

void reverseArray(int values[], int size)
{
    int start = 0;
    int end = size - 1;

    while (start < end)
    {
        int temporary = values[start];
        values[start] = values[end];
        values[end] = temporary;

        start++;
        end--;
    }
}

int main()
{
    int size;
    scanf("%d", &size);

    int values[100];
    for (int index = 0; index < size; index++)
        scanf("%d", &values[index]);

    reverseArray(values, size);

    for (int index = 0; index < size; index++)
        printf("%d ", values[index]);
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** Swap-এ `temporary` variable কেন লাগে?
**Ans:** একটা value overwrite হওয়ার আগে ধরে রাখতে।

---

## Problem 4 : Second Largest Element ⭐⭐⭐⭐⭐

### Example
```
Input:  5
        10 25 8 25 40
Output: 25
```

### Logic
`largest` আর `secondLargest` দুইটা track করি। নতুন element largest ছাড়ালে largest-কে secondLargest বানাই।

### Code
```c
#include <stdio.h>

int findSecondLargest(int values[], int size)
{
    int largest = values[0];
    int secondLargest = -1;

    for (int index = 1; index < size; index++)
    {
        if (values[index] > largest)
        {
            secondLargest = largest;
            largest = values[index];
        }
        else if (values[index] < largest && values[index] > secondLargest)
        {
            secondLargest = values[index];
        }
    }

    return secondLargest;
}

int main()
{
    int size;
    scanf("%d", &size);

    int values[100];
    for (int index = 0; index < size; index++)
        scanf("%d", &values[index]);

    printf("%d", findSecondLargest(values, size));
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** `values[index] < largest` condition কেন দরকার?
**Ans:** Duplicate largest (যেমন দুইটা 40) যাতে second largest হিসেবে না ধরা হয়।

---

## Problem 5 : Frequency of Elements ⭐⭐⭐⭐

### Example
```
Input:  6
        1 2 2 3 3 3
Output:
1 -> 1 time
2 -> 2 times
3 -> 3 times
```

### Logic
একটা `visited` array রাখি, যাতে একই element বারবার count না হয়।

### Code
```c
#include <stdio.h>

void printFrequency(int values[], int size)
{
    int visited[100] = {0};

    for (int index = 0; index < size; index++)
    {
        if (visited[index])
            continue;

        int count = 1;
        for (int next = index + 1; next < size; next++)
        {
            if (values[index] == values[next])
            {
                count++;
                visited[next] = 1;
            }
        }

        printf("%d -> %d\n", values[index], count);
    }
}

int main()
{
    int size;
    scanf("%d", &size);

    int values[100];
    for (int index = 0; index < size; index++)
        scanf("%d", &values[index]);

    printFrequency(values, size);
    return 0;
}
```

### Time Complexity
`O(n²)`

### Viva
**Q:** `visited` array কেন লাগে?
**Ans:** একই element যাতে বারবার গোনা (count) না হয়।

---
---

# 🟢 Day 5 : Sorting & Searching

---

## Problem 1 : Linear Search ⭐⭐⭐

### Example
```
Input:  5
        10 20 30 40 50
        Search: 30
Output: Found at index 2
```

### Code
```c
#include <stdio.h>

int linearSearch(int values[], int size, int target)
{
    for (int index = 0; index < size; index++)
        if (values[index] == target)
            return index;
    return -1;
}

int main()
{
    int size, target;
    scanf("%d", &size);

    int values[100];
    for (int index = 0; index < size; index++)
        scanf("%d", &values[index]);

    scanf("%d", &target);

    int position = linearSearch(values, size, target);
    if (position != -1)
        printf("Found at index %d", position);
    else
        printf("Not Found");
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** Linear Search কখন ব্যবহার করি?
**Ans:** যখন array unsorted থাকে।

---

## Problem 2 : Binary Search ⭐⭐⭐⭐⭐

### Example
```
Input:  Sorted: 10 20 30 40 50
        Search: 40
Output: Found at index 3
```

### Logic (Array অবশ্যই Sorted হতে হবে)
```
low, high নির্ণয় করি
mid = (low + high) / 2
target > mid হলে low = mid + 1
target < mid হলে high = mid - 1
```

### Dry Run (target = 40)
| low | high | mid | values[mid] |
|-----|------|-----|-------------|
| 0 | 4 | 2 | 30 (< 40 → low=3) |
| 3 | 4 | 3 | 40 ✅ Found |

### Code
```c
#include <stdio.h>

int binarySearch(int values[], int size, int target)
{
    int low = 0;
    int high = size - 1;

    while (low <= high)
    {
        int mid = (low + high) / 2;

        if (values[mid] == target)
            return mid;
        else if (values[mid] < target)
            low = mid + 1;
        else
            high = mid - 1;
    }

    return -1;
}

int main()
{
    int size, target;
    scanf("%d", &size);

    int values[100];
    for (int index = 0; index < size; index++)
        scanf("%d", &values[index]);

    scanf("%d", &target);

    int position = binarySearch(values, size, target);
    if (position != -1)
        printf("Found at index %d", position);
    else
        printf("Not Found");
    return 0;
}
```

### Time Complexity
`O(log n)`

### Viva
**Q:** Binary Search-এর precondition কী?
**Ans:** Array অবশ্যই Sorted হতে হবে।

### Common Mistake
❌ Unsorted array-তে Binary Search চালানো — ভুল result দেবে।

---

## Problem 3 : Bubble Sort ⭐⭐⭐⭐

### Logic
পাশাপাশি দুইটা element compare করে বড়টাকে ডান দিকে ঠেলে দিই। প্রতি pass-এ সবচেয়ে বড় element শেষে চলে যায়।

### Code
```c
#include <stdio.h>

void bubbleSort(int values[], int size)
{
    for (int pass = 0; pass < size - 1; pass++)
    {
        for (int index = 0; index < size - pass - 1; index++)
        {
            if (values[index] > values[index + 1])
            {
                int temporary = values[index];
                values[index] = values[index + 1];
                values[index + 1] = temporary;
            }
        }
    }
}

int main()
{
    int size;
    scanf("%d", &size);

    int values[100];
    for (int index = 0; index < size; index++)
        scanf("%d", &values[index]);

    bubbleSort(values, size);

    for (int index = 0; index < size; index++)
        printf("%d ", values[index]);
    return 0;
}
```

### Time Complexity
`O(n²)`

### Viva
**Q:** ভিতরের loop `size - pass - 1` পর্যন্ত কেন?
**Ans:** প্রতি pass-এ শেষের element গুলো already sorted হয়ে যায়, তাই আবার compare করার দরকার নেই।

---

## Problem 4 : Selection Sort ⭐⭐⭐⭐

### Logic
প্রতিবার বাকি অংশ থেকে সবচেয়ে ছোট element খুঁজে সামনে বসাই।

### Code
```c
#include <stdio.h>

void selectionSort(int values[], int size)
{
    for (int current = 0; current < size - 1; current++)
    {
        int minimumIndex = current;

        for (int index = current + 1; index < size; index++)
            if (values[index] < values[minimumIndex])
                minimumIndex = index;

        int temporary = values[current];
        values[current] = values[minimumIndex];
        values[minimumIndex] = temporary;
    }
}

int main()
{
    int size;
    scanf("%d", &size);

    int values[100];
    for (int index = 0; index < size; index++)
        scanf("%d", &values[index]);

    selectionSort(values, size);

    for (int index = 0; index < size; index++)
        printf("%d ", values[index]);
    return 0;
}
```

### Time Complexity
`O(n²)`

### Viva
**Q:** Selection Sort আর Bubble Sort-এর পার্থক্য?
**Ans:** Selection Sort প্রতি pass-এ শুধু একবার swap করে (minimum খুঁজে), Bubble Sort বারবার swap করে।

---

## Problem 5 : Insertion Sort ⭐⭐⭐⭐

### Logic
তাস সাজানোর মতো — প্রতিটা নতুন element-কে তার সঠিক জায়গায় আগের sorted অংশে বসাই।

### Code
```c
#include <stdio.h>

void insertionSort(int values[], int size)
{
    for (int current = 1; current < size; current++)
    {
        int key = values[current];
        int index = current - 1;

        while (index >= 0 && values[index] > key)
        {
            values[index + 1] = values[index];
            index--;
        }

        values[index + 1] = key;
    }
}

int main()
{
    int size;
    scanf("%d", &size);

    int values[100];
    for (int index = 0; index < size; index++)
        scanf("%d", &values[index]);

    insertionSort(values, size);

    for (int index = 0; index < size; index++)
        printf("%d ", values[index]);
    return 0;
}
```

### Time Complexity
`O(n²)` (best case sorted হলে `O(n)`)

### Viva
**Q:** Insertion Sort কোথায় দ্রুত?
**Ans:** প্রায়-sorted (nearly sorted) array-তে খুব দ্রুত কাজ করে।

---

## 🧠 Sorting & Searching Cheat Sheet
| Algorithm | Best | Average | Worst |
|-----------|------|---------|-------|
| Linear Search | O(1) | O(n) | O(n) |
| Binary Search | O(1) | O(log n) | O(log n) |
| Bubble Sort | O(n) | O(n²) | O(n²) |
| Selection Sort | O(n²) | O(n²) | O(n²) |
| Insertion Sort | O(n) | O(n²) | O(n²) |

---
---

# 🟢 Day 6 : String

> String হলো `char` array যার শেষে `'\0'` (null character) থাকে।

---

## Problem 1 : String Length ⭐⭐⭐

### Example
```
Input:  Hello
Output: 5
```

### Logic
`'\0'` না আসা পর্যন্ত count করব।

### Code
```c
#include <stdio.h>

int stringLength(char text[])
{
    int length = 0;
    while (text[length] != '\0')
        length++;
    return length;
}

int main()
{
    char text[100];
    scanf("%s", text);

    printf("%d", stringLength(text));
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** String-এর শেষ কীভাবে বোঝা যায়?
**Ans:** `'\0'` (null character) দিয়ে।

---

## Problem 2 : Reverse a String ⭐⭐⭐⭐

### Example
```
Input:  hello
Output: olleh
```

### Code
```c
#include <stdio.h>
#include <string.h>

void reverseString(char text[])
{
    int start = 0;
    int end = strlen(text) - 1;

    while (start < end)
    {
        char temporary = text[start];
        text[start] = text[end];
        text[end] = temporary;

        start++;
        end--;
    }
}

int main()
{
    char text[100];
    scanf("%s", text);

    reverseString(text);
    printf("%s", text);
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** `strlen()` কোন header-এ আছে?
**Ans:** `<string.h>`।

---

## Problem 3 : Count Vowels ⭐⭐⭐

### Example
```
Input:  education
Output: 5
```

### Code
```c
#include <stdio.h>

int countVowels(char text[])
{
    int count = 0;

    for (int index = 0; text[index] != '\0'; index++)
    {
        char character = text[index];
        if (character == 'a' || character == 'e' || character == 'i' ||
            character == 'o' || character == 'u' ||
            character == 'A' || character == 'E' || character == 'I' ||
            character == 'O' || character == 'U')
        {
            count++;
        }
    }

    return count;
}

int main()
{
    char text[100];
    scanf("%s", text);

    printf("%d", countVowels(text));
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** Uppercase আর lowercase দুইটাই check করি কেন?
**Ans:** যাতে `A` এবং `a` — দুই ক্ষেত্রেই vowel ধরা পড়ে।

---

## Problem 4 : String Palindrome ⭐⭐⭐⭐

### Example
```
Input:  madam
Output: Palindrome
```

### Code
```c
#include <stdio.h>
#include <string.h>

int isPalindrome(char text[])
{
    int start = 0;
    int end = strlen(text) - 1;

    while (start < end)
    {
        if (text[start] != text[end])
            return 0;
        start++;
        end--;
    }

    return 1;
}

int main()
{
    char text[100];
    scanf("%s", text);

    if (isPalindrome(text))
        printf("Palindrome");
    else
        printf("Not Palindrome");
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** Number Palindrome আর String Palindrome-এর পার্থক্য?
**Ans:** Number-এ `%10, /10` দিয়ে reverse করি; String-এ দুই প্রান্ত থেকে character compare করি।

---

## Problem 5 : Count Words ⭐⭐⭐⭐

### Example
```
Input:  I love C programming
Output: 4
```

### Logic
Space থেকে non-space-এ যাওয়ার মুহূর্তে একটা নতুন word শুরু হয়।

### Code
```c
#include <stdio.h>

int countWords(char text[])
{
    int count = 0;
    int insideWord = 0;

    for (int index = 0; text[index] != '\0'; index++)
    {
        if (text[index] != ' ')
        {
            if (insideWord == 0)
            {
                count++;
                insideWord = 1;
            }
        }
        else
        {
            insideWord = 0;
        }
    }

    return count;
}

int main()
{
    char text[100];
    fgets(text, sizeof(text), stdin);   // space সহ line পড়তে fgets

    printf("%d", countWords(text));
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** Space সহ পুরো line পড়তে `scanf("%s")` কাজ করে না কেন?
**Ans:** `scanf("%s")` space পেলে থেমে যায়; পুরো line পড়তে `fgets()` লাগে।

---
---

# 🟢 Day 7 : Function + Recursion

---

## Problem 1 : Factorial using Recursion ⭐⭐⭐⭐⭐

### Logic
```
factorial(n) = n × factorial(n-1)
Base case: factorial(0) = 1
```

### Dry Run (n = 4)
```
factorial(4) = 4 × factorial(3)
             = 4 × 3 × factorial(2)
             = 4 × 3 × 2 × factorial(1)
             = 4 × 3 × 2 × 1 = 24
```

### Code
```c
#include <stdio.h>

long long factorial(int number)
{
    if (number == 0)
        return 1;                       // Base case
    return number * factorial(number - 1);  // Recursive call
}

int main()
{
    int number;
    scanf("%d", &number);

    printf("%lld", factorial(number));
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** Base case না থাকলে কী হবে?
**Ans:** Function থামবে না — infinite recursion হয়ে Stack Overflow হবে।

---

## Problem 2 : Fibonacci using Recursion ⭐⭐⭐⭐

### Code
```c
#include <stdio.h>

int fibonacci(int position)
{
    if (position == 0)
        return 0;
    if (position == 1)
        return 1;
    return fibonacci(position - 1) + fibonacci(position - 2);
}

int main()
{
    int terms;
    scanf("%d", &terms);

    for (int index = 0; index < terms; index++)
        printf("%d ", fibonacci(index));
    return 0;
}
```

### Time Complexity
`O(2ⁿ)` — তাই বড় n-এ loop version ভালো।

### Viva
**Q:** এখানে দুইটা base case কেন?
**Ans:** Fibonacci-এর প্রথম দুইটা মান (0 এবং 1) fixed, তাই।

---

## Problem 3 : Sum of First N Natural Numbers (Recursion) ⭐⭐⭐

### Example
```
Input:  5
Output: 15   (1+2+3+4+5)
```

### Logic
```
sum(n) = n + sum(n-1)
Base case: sum(0) = 0
```

### Code
```c
#include <stdio.h>

int calculateSum(int number)
{
    if (number == 0)
        return 0;                       // Base case
    return number + calculateSum(number - 1);
}

int main()
{
    int number;
    scanf("%d", &number);

    printf("%d", calculateSum(number));
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** Recursion-এ প্রতিটা call কোথায় জমা থাকে?
**Ans:** Call Stack-এ; base case-এ পৌঁছালে উল্টো দিকে (unwind হয়ে) result ফেরত আসে।

---

## Problem 4 : Power (xⁿ) using Recursion ⭐⭐⭐⭐

### Example
```
Input:  2 5
Output: 32   (2^5)
```

### Logic
```
power(x, n) = x × power(x, n-1)
Base case: power(x, 0) = 1
```

### Code
```c
#include <stdio.h>

long long calculatePower(int base, int exponent)
{
    if (exponent == 0)
        return 1;                       // Base case
    return base * calculatePower(base, exponent - 1);
}

int main()
{
    int base, exponent;
    scanf("%d %d", &base, &exponent);

    printf("%lld", calculatePower(base, exponent));
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** যেকোনো সংখ্যার `power 0` = 1 কেন?
**Ans:** গণিতের নিয়ম — `x⁰ = 1`, এটাই base case হিসেবে ব্যবহার করি।

---

## Problem 5 : Sum of Digits using Recursion ⭐⭐⭐⭐

### Example
```
Input:  4567
Output: 22
```

### Logic
```
digitSum(n) = (n % 10) + digitSum(n / 10)
Base case: digitSum(0) = 0
```

### Code
```c
#include <stdio.h>

int digitSum(int number)
{
    if (number == 0)
        return 0;                       // Base case
    return (number % 10) + digitSum(number / 10);
}

int main()
{
    int number;
    scanf("%d", &number);

    printf("%d", digitSum(number));
    return 0;
}
```

### Time Complexity
`O(log₁₀ n)`

### Viva
**Q:** একই কাজ loop দিয়েও হয়, তাহলে recursion কখন ভালো?
**Ans:** যেখানে সমস্যাটা ছোট sub-problem-এ ভাঙা যায় (tree, factorial, tower of hanoi) — সেখানে recursion সহজ ও পরিষ্কার।

---
---

# 🟢 Day 8 : Pointer

> Pointer হলো এমন একটা variable যা অন্য variable-এর **address** ধরে রাখে।
> `&` = address-of, `*` = dereference (address-এর ভিতরের value)।

---

## Problem 1 : Swap Two Numbers using Pointer ⭐⭐⭐⭐⭐

### Logic
Pointer দিয়ে original variable-এর address পাঠাই, তাই function-এর ভিতরের পরিবর্তন বাইরেও থাকে (Call by Reference)।

### Code
```c
#include <stdio.h>

void swap(int *firstPointer, int *secondPointer)
{
    int temporary = *firstPointer;
    *firstPointer = *secondPointer;
    *secondPointer = temporary;
}

int main()
{
    int firstNumber, secondNumber;
    scanf("%d %d", &firstNumber, &secondNumber);

    swap(&firstNumber, &secondNumber);

    printf("%d %d", firstNumber, secondNumber);
    return 0;
}
```

### Time Complexity
`O(1)`

### Viva
**Q:** `*` আর `&` এর পার্থক্য?
**Ans:** `&` = address নেয় (address-of), `*` = ঐ address-এর value নেয় (dereference)।

### Common Mistake
❌ Pointer ছাড়া swap করলে (Call by Value) main-এ পরিবর্তন আসবে না।

---

## Problem 2 : Value & Address using Pointer ⭐⭐⭐

### Example
```
Value   = 25
Address = 0x7ffee... (machine অনুযায়ী ভিন্ন)
Via Pointer = 25
```

### Code
```c
#include <stdio.h>

int main()
{
    int number = 25;
    int *pointer = &number;   // pointer এখন number-এর address ধরে রাখল

    printf("Value            : %d\n", number);
    printf("Address          : %p\n", (void *)&number);
    printf("Value via Pointer: %d\n", *pointer);   // dereference

    return 0;
}
```

### Time Complexity
`O(1)`

### Viva
**Q:** `int *pointer = &number;` মানে কী?
**Ans:** `pointer` একটা variable যা `number`-এর address ধরে রাখে; `*pointer` দিয়ে সেই value পড়া যায়।

### Common Mistake
❌ Address print করতে `%d` ব্যবহার — সঠিক format `%p`।

---

## Problem 3 : Sum of Array using Pointer ⭐⭐⭐⭐

### Example
```
Input:  5
        10 20 30 40 50
Output: Sum = 150
```

### Logic
Array-এর নাম মূলত প্রথম element-এর address। `*(values + index)` = `values[index]`।

### Code
```c
#include <stdio.h>

int calculateSum(int *values, int size)
{
    int sum = 0;
    for (int index = 0; index < size; index++)
        sum += *(values + index);   // pointer দিয়ে element access
    return sum;
}

int main()
{
    int size;
    scanf("%d", &size);

    int values[100];
    for (int index = 0; index < size; index++)
        scanf("%d", &values[index]);

    printf("Sum = %d", calculateSum(values, size));
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** `*(values + index)` আর `values[index]` কি এক?
**Ans:** হ্যাঁ, C-তে দুইটা সম্পূর্ণ সমান — array indexing আসলে pointer arithmetic।

---

## Problem 4 : Pointer Arithmetic ⭐⭐⭐⭐

### Example
```
values = {10, 20, 30}
*p       = 10
*(p + 1) = 20
*(p + 2) = 30
```

### Logic
Pointer-এ `+1` করলে সে পরের element-এ যায় (data type-এর size অনুযায়ী address বাড়ে)।

### Code
```c
#include <stdio.h>

int main()
{
    int values[3] = {10, 20, 30};
    int *pointer = values;   // প্রথম element-এর address

    for (int index = 0; index < 3; index++)
    {
        printf("%d ", *pointer);
        pointer++;           // পরের element-এ move
    }

    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** `pointer++` করলে address কত বাড়ে?
**Ans:** `int`-এর ক্ষেত্রে সাধারণত 4 byte (data type-এর size অনুযায়ী), 1 নয়।

### Common Mistake
❌ Pointer কে array-র সীমার বাইরে বাড়ালে (out of bounds) undefined behavior হয়।

---
---

# 🟢 Day 9 : Structure

> Structure হলো একটা user-defined data type — ভিন্ন ভিন্ন type-এর data একসাথে রাখা যায়।

---

## Problem 1 : Student Structure ⭐⭐⭐⭐

### Problem
একজন student-এর roll, name, marks store করে print কর।

### Code
```c
#include <stdio.h>

struct Student
{
    int roll;
    char name[50];
    float marks;
};

int main()
{
    struct Student student;

    scanf("%d", &student.roll);
    scanf("%s", student.name);
    scanf("%f", &student.marks);

    printf("Roll : %d\n", student.roll);
    printf("Name : %s\n", student.name);
    printf("Marks: %.2f\n", student.marks);
    return 0;
}
```

### Time Complexity
`O(1)`

### Viva
**Q:** Structure কী?
**Ans:** ভিন্ন ভিন্ন type-এর একাধিক data একসাথে রাখার user-defined data type।
**Q:** Array আর Structure-এর পার্থক্য?
**Ans:** Array একই type-এর data রাখে; Structure ভিন্ন type-এর data একসাথে রাখে।

---

## Problem 2 : Array of Students (Student Management) ⭐⭐⭐⭐⭐

### Problem
n জন student-এর roll, name, marks নাও এবং সবচেয়ে বেশি marks পাওয়া student-কে বের কর।

### Example
```
Input:
2
101 Rahim 85.5
102 Karim 92.0
Output:
Topper: Karim (92.00)
```

### Code
```c
#include <stdio.h>

struct Student
{
    int roll;
    char name[50];
    float marks;
};

int main()
{
    int count;
    scanf("%d", &count);

    struct Student students[100];
    for (int index = 0; index < count; index++)
        scanf("%d %s %f", &students[index].roll,
                          students[index].name,
                          &students[index].marks);

    int topperIndex = 0;
    for (int index = 1; index < count; index++)
        if (students[index].marks > students[topperIndex].marks)
            topperIndex = index;

    printf("Topper: %s (%.2f)", students[topperIndex].name,
                                students[topperIndex].marks);
    return 0;
}
```

### Time Complexity
`O(n)`

### Viva
**Q:** `struct Student students[100];` মানে কী?
**Ans:** 100 জন student রাখার জন্য structure-এর একটা array — অর্থাৎ array of structure।

---

## Problem 3 : Passing Structure to Function ⭐⭐⭐⭐

### Problem
একটা structure function-এ pass করে তার data print কর।

### Code
```c
#include <stdio.h>

struct Student
{
    int roll;
    char name[50];
    float marks;
};

void displayStudent(struct Student student)   // structure by value pass
{
    printf("Roll : %d\n", student.roll);
    printf("Name : %s\n", student.name);
    printf("Marks: %.2f\n", student.marks);
}

int main()
{
    struct Student student;
    scanf("%d %s %f", &student.roll, student.name, &student.marks);

    displayStudent(student);
    return 0;
}
```

### Time Complexity
`O(1)`

### Viva
**Q:** Structure function-এ pass করার দুইটা উপায় কী?
**Ans:** (1) By Value — copy যায়। (2) By Reference — pointer (`struct Student *`) পাঠাই, বড় structure-এ efficient।

---
---

# 🟢 Day 10 : File Handling

> File হলো hard disk-এ স্থায়ীভাবে (permanently) data রাখার উপায়।
> `FILE *` pointer দিয়ে file handle করি। Mode: `"w"` write, `"r"` read, `"a"` append।

---

## Problem 1 : File Write + Read ⭐⭐⭐⭐

### Problem
একটা file-এ লেখা (write) করে আবার পড়া (read)।

### Code
```c
#include <stdio.h>

int main()
{
    FILE *filePointer;

    // ---- Write ----
    filePointer = fopen("data.txt", "w");
    if (filePointer == NULL)
    {
        printf("File open failed");
        return 1;
    }
    fprintf(filePointer, "Assistant Programmer");
    fclose(filePointer);

    // ---- Read ----
    char text[100];
    filePointer = fopen("data.txt", "r");
    if (filePointer == NULL)
    {
        printf("File open failed");
        return 1;
    }
    fgets(text, sizeof(text), filePointer);
    fclose(filePointer);

    printf("File Content: %s", text);
    return 0;
}
```

### Time Complexity
`O(n)` (file size অনুযায়ী)

### Viva
**Q:** `"w"` আর `"r"` mode-এর পার্থক্য?
**Ans:** `"w"` = write (আগের content মুছে নতুন করে লেখে), `"r"` = read (শুধু পড়ে)।
**Q:** `fclose()` কেন দরকার?
**Ans:** File-এর buffer flush করে resource মুক্ত করতে।

### Common Mistake
❌ `fopen`-এর পর `NULL` check না করলে file না খুললে program crash করতে পারে।
❌ `fclose()` না করলে data ঠিকমতো save নাও হতে পারে।

---

## Problem 2 : Append to File ⭐⭐⭐⭐

### Problem
আগের content না মুছে file-এর শেষে নতুন line যোগ কর।

### Code
```c
#include <stdio.h>

int main()
{
    FILE *filePointer = fopen("data.txt", "a");   // append mode
    if (filePointer == NULL)
    {
        printf("File open failed");
        return 1;
    }

    fprintf(filePointer, "New line added\n");
    fclose(filePointer);

    printf("Appended successfully");
    return 0;
}
```

### Time Complexity
`O(1)` (এক line লেখা)

### Viva
**Q:** `"w"` আর `"a"` mode-এর পার্থক্য?
**Ans:** `"w"` আগের সব content মুছে নতুন করে লেখে; `"a"` আগের content রেখে শেষে যোগ করে।

### Common Mistake
❌ ভুল করে `"w"` দিলে পুরনো data মুছে যাবে।

---

## Problem 3 : Count Characters & Lines in a File ⭐⭐⭐⭐

### Problem
একটা file-এ কতগুলো character এবং কত line আছে গণনা কর।

### Logic
Character একটা একটা করে পড়ব (`fgetc`); `'\n'` পেলে line count বাড়াব।

### Code
```c
#include <stdio.h>

int main()
{
    FILE *filePointer = fopen("data.txt", "r");
    if (filePointer == NULL)
    {
        printf("File open failed");
        return 1;
    }

    int characterCount = 0;
    int lineCount = 0;
    char character;

    while ((character = fgetc(filePointer)) != EOF)
    {
        characterCount++;
        if (character == '\n')
            lineCount++;
    }

    fclose(filePointer);

    printf("Characters: %d\n", characterCount);
    printf("Lines: %d\n", lineCount);
    return 0;
}
```

### Time Complexity
`O(n)` (file-এর character সংখ্যার সমান)

### Viva
**Q:** `EOF` কী?
**Ans:** End Of File — file-এর শেষ বোঝায়; এখানে পৌঁছালে reading loop থামে।
**Q:** `fgetc()` কী করে?
**Ans:** File থেকে একটা character পড়ে পরের position-এ চলে যায়।

### Common Mistake
❌ শেষ line-এ `'\n'` না থাকলে line count এক কম আসতে পারে।

---
---

# 🧠 One-Night Revision — Big-O Cheat Sheet

| Problem | Time Complexity |
|---------|-----------------|
| Even/Odd, Swap, Largest | O(1) |
| Factorial, Fibonacci (loop), Array sum/max | O(n) |
| Reverse/Sum of digits, GCD | O(log n) |
| Prime Check | O(√n) |
| Binary Search | O(log n) |
| Bubble / Selection / Insertion Sort | O(n²) |
| Frequency count | O(n²) |
| Fibonacci (recursion) | O(2ⁿ) |

---

# 🎤 Quick Viva Fire-Round

1. **`%` কী?** → Modulus (remainder) operator।
2. **Prime check √n পর্যন্ত কেন?** → বাকিটা duplicate divisor, অপ্রয়োজনীয়।
3. **`long long` কেন?** → int overflow এড়াতে।
4. **Binary Search-এর শর্ত?** → Array sorted হতে হবে।
5. **Call by Value vs Reference?** → Value = copy পাঠায়; Reference = address (pointer) পাঠায়, original বদলায়।
6. **String-এর শেষ?** → `'\0'` null character।
7. **Structure vs Array?** → Structure ভিন্ন type, Array একই type।
8. **Recursion-এ base case কেন?** → না থাকলে infinite loop → Stack Overflow।
9. **`fopen` NULL check কেন?** → File না খুললে crash এড়াতে।
10. **GCD-এর algorithm?** → Euclidean Algorithm।

---

> ✅ **শেষ কথা:** প্রতিটা Problem নিজে হাতে code করে compile করবে। Logic বুঝে করলে Viva-তে যেকোনো twist এলেও উত্তর দিতে পারবে। Best of luck! 🚀

[[#📖 Summary / Index — এখানে click করো|⬆️ Index-এ ফিরে যাও]]

---
---

<a id="sql-dbms"></a>

# 🟩 PART B : SQL / DBMS

> এই অংশটা Assistant Programmer পরীক্ষার **DBMS + SQL** এর জন্য।
> প্রতিটা topic-এ থাকবে: **Concept → Syntax → Example Query → Viva/MCQ**

---

## 📌 5 Day Plan (SQL / DBMS)

| Day | Topic | Priority |
|-----|-------|----------|
| **Day 1** | Basics + DDL + Constraints | ⭐⭐⭐⭐ |
| **Day 2** | DML + WHERE + Operators | ⭐⭐⭐⭐⭐ |
| **Day 3** | Aggregate + GROUP BY + HAVING | ⭐⭐⭐⭐⭐ |
| **Day 4** | JOIN + Subquery + View | ⭐⭐⭐⭐⭐ |
| **Day 5** | Keys + Normalization + ACID (Theory) | ⭐⭐⭐⭐⭐ |

---
---

# 🟢 SQL Day 1 : Basics + DDL + Constraints

### DBMS vs RDBMS
- **DBMS:** data রাখে file আকারে, relation (table-এর মধ্যে সম্পর্ক) কম।
- **RDBMS:** data রাখে **table (row + column)** আকারে, table-এর মধ্যে relation থাকে। যেমন: MySQL, Oracle, SQL Server।

### Common Data Types
```
INT        → পূর্ণসংখ্যা
VARCHAR(n) → পরিবর্তনশীল length text
CHAR(n)    → নির্দিষ্ট length text
FLOAT/DECIMAL → দশমিক সংখ্যা
DATE       → তারিখ
```

### DDL (Data Definition Language) — structure নিয়ে কাজ
```sql
-- Table তৈরি
CREATE TABLE Student (
    roll INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    marks FLOAT
);

-- Column যোগ / পরিবর্তন
ALTER TABLE Student ADD address VARCHAR(100);

-- সব row মুছবে কিন্তু structure থাকবে
TRUNCATE TABLE Student;

-- পুরো table মুছে ফেলবে
DROP TABLE Student;
```

### Constraints (⭐⭐⭐⭐⭐)
| Constraint | কাজ |
|-----------|-----|
| `PRIMARY KEY` | Unique + Not Null, প্রতিটা row আলাদা করে চেনায় |
| `FOREIGN KEY` | অন্য table-এর PK-কে reference করে |
| `UNIQUE` | ডুপ্লিকেট value দেয় না |
| `NOT NULL` | খালি রাখা যাবে না |
| `CHECK` | শর্ত মানতে হবে (যেমন marks >= 0) |
| `DEFAULT` | value না দিলে default বসে |

### 🎤 Viva — DELETE vs TRUNCATE vs DROP
| | DELETE | TRUNCATE | DROP |
|--|--------|----------|------|
| কী মুছে | নির্দিষ্ট row | সব row | পুরো table |
| WHERE | দেওয়া যায় | যায় না | — |
| Structure | থাকে | থাকে | মুছে যায় |
| Rollback | করা যায় | সাধারণত না | না |
| Type | DML | DDL | DDL |

---
---

# 🟢 SQL Day 2 : DML + WHERE + Operators

### DML (Data Manipulation Language) — data নিয়ে কাজ
```sql
-- Insert
INSERT INTO Student (roll, name, marks) VALUES (101, 'Rahim', 85);

-- Update
UPDATE Student SET marks = 90 WHERE roll = 101;

-- Delete
DELETE FROM Student WHERE roll = 101;

-- Select
SELECT * FROM Student;
SELECT name, marks FROM Student;
```

### WHERE + Operators
```sql
SELECT * FROM Student WHERE marks >= 80;
SELECT * FROM Student WHERE marks BETWEEN 40 AND 60;
SELECT * FROM Student WHERE roll IN (101, 102, 103);
SELECT * FROM Student WHERE name LIKE 'R%';     -- R দিয়ে শুরু
SELECT * FROM Student WHERE marks IS NULL;
SELECT * FROM Student WHERE marks > 40 AND name LIKE '%a%';
```

### ORDER BY / DISTINCT / LIMIT
```sql
SELECT * FROM Student ORDER BY marks DESC;   -- বড় থেকে ছোট
SELECT DISTINCT name FROM Student;           -- ইউনিক নাম
SELECT * FROM Student LIMIT 5;               -- প্রথম ৫টা (MySQL)
```

### 🎤 Viva
**Q:** `LIKE 'R%'` আর `LIKE '%R'` এর পার্থক্য?
**Ans:** `'R%'` → R দিয়ে শুরু; `'%R'` → R দিয়ে শেষ। `%` = যেকোনো সংখ্যক character।

---
---

# 🟢 SQL Day 3 : Aggregate + GROUP BY + HAVING

### Aggregate Functions
```sql
SELECT COUNT(*) FROM Student;        -- মোট row
SELECT SUM(marks) FROM Student;      -- যোগফল
SELECT AVG(marks) FROM Student;      -- গড়
SELECT MAX(marks), MIN(marks) FROM Student;
```

### GROUP BY (⭐⭐⭐⭐⭐)
```sql
-- প্রতিটা department-এ কতজন student
SELECT department, COUNT(*) 
FROM Student 
GROUP BY department;
```

### HAVING (group-এর উপর condition)
```sql
-- যে department-এ ৫ জনের বেশি student
SELECT department, COUNT(*) 
FROM Student 
GROUP BY department 
HAVING COUNT(*) > 5;
```

### 🎤 Viva — WHERE vs HAVING
| WHERE | HAVING |
|-------|--------|
| Group হওয়ার **আগে** row filter করে | Group হওয়ার **পরে** filter করে |
| Aggregate function চলে না | Aggregate function চলে (`COUNT`, `SUM`) |

---
---

# 🟢 SQL Day 4 : JOIN + Subquery + View

### JOIN (⭐⭐⭐⭐⭐ — সবচেয়ে গুরুত্বপূর্ণ)
দুই table-এর data মিলিয়ে দেখানোর জন্য JOIN।
```sql
-- INNER JOIN → দুই table-এই মিল থাকা row
SELECT s.name, d.dept_name
FROM Student s
INNER JOIN Department d ON s.dept_id = d.id;

-- LEFT JOIN → বাম table-এর সব row + ডানের মিল
SELECT s.name, d.dept_name
FROM Student s
LEFT JOIN Department d ON s.dept_id = d.id;
```
| JOIN | কী দেখায় |
|------|----------|
| INNER | দুই table-এ মিল থাকা row |
| LEFT | বাম table-এর সব + ডানের মিল |
| RIGHT | ডান table-এর সব + বামের মিল |
| FULL | দুই table-এর সব row |

### Subquery (Query-র ভিতরে Query)
```sql
-- গড় marks-এর বেশি পাওয়া student
SELECT name FROM Student 
WHERE marks > (SELECT AVG(marks) FROM Student);
```

### 🔥 2nd Highest Salary (খুব common প্রশ্ন)
```sql
SELECT MAX(salary) FROM Employee 
WHERE salary < (SELECT MAX(salary) FROM Employee);
```

### View (Virtual Table)
```sql
CREATE VIEW TopStudents AS
SELECT name, marks FROM Student WHERE marks > 80;
```

### 🎤 Viva
**Q:** INNER JOIN vs LEFT JOIN?
**Ans:** INNER শুধু মিল থাকা row দেখায়; LEFT বাম table-এর সব row দেখায়, ডানে মিল না থাকলে `NULL` বসে।

---
---

# 🟢 SQL Day 5 : Keys + Normalization + ACID (Theory)

### Keys (⭐⭐⭐⭐⭐)
| Key | মানে |
|-----|------|
| **Primary Key** | Unique + Not Null, row চেনায় |
| **Foreign Key** | অন্য table-এর PK reference করে |
| **Candidate Key** | যেসব column PK হওয়ার যোগ্য |
| **Super Key** | যেকোনো key-এর সেট যা row চেনায় |
| **Composite Key** | একাধিক column মিলে PK |

### Normalization (redundancy কমায়)
| Form | নিয়ম (সহজভাবে) |
|------|-----------------|
| **1NF** | প্রতিটা cell-এ single (atomic) value |
| **2NF** | 1NF + কোনো partial dependency নেই |
| **3NF** | 2NF + কোনো transitive dependency নেই |
| **BCNF** | 3NF-এর কঠোর version |

### ACID Properties (Transaction-এর জন্য)
| | মানে |
|--|------|
| **A**tomicity | পুরোটা হবে, নাহলে কিছুই হবে না |
| **C**onsistency | database সবসময় valid state-এ থাকবে |
| **I**solation | একাধিক transaction একে অপরকে বিরক্ত করবে না |
| **D**urability | commit হলে data স্থায়ীভাবে থাকবে |

### TCL & DCL
```sql
COMMIT;              -- পরিবর্তন স্থায়ী করা
ROLLBACK;            -- পরিবর্তন বাতিল
SAVEPOINT point1;    -- মাঝপথে চেকপয়েন্ট

GRANT SELECT ON Student TO user1;   -- permission দেওয়া
REVOKE SELECT ON Student FROM user1;-- permission কেড়ে নেওয়া
```

---

## 🎤 SQL — Top 10 Viva/MCQ (must know)
1. **DELETE vs TRUNCATE vs DROP** — পার্থক্য
2. **WHERE vs HAVING** — কখন কোনটা
3. **Primary Key vs Unique vs Foreign Key**
4. **INNER JOIN vs LEFT JOIN**
5. **Normalization কেন দরকার?** → redundancy ও anomaly কমায়
6. **ACID কী?**
7. **DDL / DML / DCL / TCL** — কোন command কোথায়
8. **2nd highest salary** query
9. **CHAR vs VARCHAR** → CHAR fixed length, VARCHAR variable
10. **View vs Table** → View হলো virtual, নিজে data রাখে না

---

## 🔥 Command One-Line Cheat
```
DDL → CREATE, ALTER, DROP, TRUNCATE    (structure)
DML → INSERT, UPDATE, DELETE, SELECT   (data)
DCL → GRANT, REVOKE                    (permission)
TCL → COMMIT, ROLLBACK, SAVEPOINT      (transaction)
```

---

> ✅ **শেষ কথা:** SQL-এ Query নিজে হাতে লিখে practice করবে (MySQL/online SQL editor)। JOIN, GROUP BY আর Normalization ভালো করে বুঝলে DBMS অংশে ভালো করবে। Best of luck! 🚀

[[#📖 Summary / Index — এখানে click করো|⬆️ Index-এ ফিরে যাও]]

---
---

<a id="linux"></a>

# 🐧 PART C : LINUX

> Assistant Programmer পরীক্ষায় Linux থেকে সাধারণত **Command, File Permission, Process, আর Basic Concept** নিয়ে প্রশ্ন আসে।
> প্রতিটা section-এ থাকবে: **Command → কাজ → Example → Viva/Common Problem**

---

## 📌 Linux Topic Plan

| # | Topic | Priority |
|---|-------|----------|
| 1 | File & Directory Commands | ⭐⭐⭐⭐⭐ |
| 2 | File Permission (chmod/chown) | ⭐⭐⭐⭐⭐ |
| 3 | Process Management | ⭐⭐⭐⭐ |
| 4 | User & System Info | ⭐⭐⭐ |
| 5 | Searching & Text | ⭐⭐⭐⭐ |
| 6 | Networking Basics | ⭐⭐⭐ |

---
---

# 🟢 Linux 1 : File & Directory Commands (⭐⭐⭐⭐⭐)

| Command | কাজ |
|---------|-----|
| `pwd` | বর্তমান directory-র path দেখায় |
| `ls` | file/folder তালিকা (`ls -l` details, `ls -a` hidden সহ) |
| `cd folder` | directory-তে ঢোকা (`cd ..` এক ধাপ পিছনে) |
| `mkdir name` | নতুন directory তৈরি |
| `rmdir name` | খালি directory মুছে |
| `rm file` | file মুছে (`rm -r folder` সহ ভিতরের সব) |
| `cp a b` | file copy |
| `mv a b` | file move বা rename |
| `touch file` | খালি file তৈরি |
| `cat file` | file-এর content দেখায় |
| `clear` | screen পরিষ্কার |

### Example
```bash
mkdir project
cd project
touch main.c
ls -l
```

### ⚠️ Common Problem
- **`rm -rf /`** কখনো চালাবে না — পুরো system মুছে ফেলে! (খুব বিপজ্জনক)
- `rmdir` শুধু **খালি** folder মুছে; ভিতরে file থাকলে `rm -r` লাগবে।

### 🎤 Viva
**Q:** `rm` আর `rmdir`-এর পার্থক্য?
**Ans:** `rm` file মুছে; `rmdir` শুধু খালি directory মুছে।

---
---

# 🟢 Linux 2 : File Permission (⭐⭐⭐⭐⭐ — সবচেয়ে বেশি আসে)

### Permission বোঝা
`ls -l` করলে দেখা যায়: `-rwxr-xr--`
```
r = read (4)
w = write (2)
x = execute (1)
```
তিন ভাগ: **Owner | Group | Others**

### chmod (permission পরিবর্তন)
```bash
chmod 755 file     # rwx r-x r-x
chmod 644 file     # rw- r-- r--
chmod +x script.sh # execute permission যোগ
```
| Number | Permission |
|--------|-----------|
| 7 | rwx (4+2+1) |
| 6 | rw- (4+2) |
| 5 | r-x (4+1) |
| 4 | r-- (4) |

### chown (owner পরিবর্তন)
```bash
chown user file
chown user:group file
```

### 🎤 Viva
**Q:** `chmod 777` মানে কী?
**Ans:** Owner, Group, Others — সবার জন্য read + write + execute (সম্পূর্ণ অ্যাক্সেস)।
**Q:** `chmod` vs `chown`?
**Ans:** `chmod` permission বদলায়; `chown` owner বদলায়।

### ⚠️ Common Problem
- **"Permission denied"** → file-এ execute/write permission নেই → `chmod +x file` দাও।

---
---

# 🟢 Linux 3 : Process Management (⭐⭐⭐⭐)

| Command | কাজ |
|---------|-----|
| `ps` | চলমান process দেখায় (`ps -ef` সব) |
| `top` | live process + CPU/RAM ব্যবহার |
| `kill PID` | নির্দিষ্ট process বন্ধ |
| `kill -9 PID` | জোর করে (force) বন্ধ |
| `jobs` | background job তালিকা |
| `bg` / `fg` | background / foreground-এ পাঠানো |
| `command &` | process background-এ চালানো |

### Example
```bash
ps -ef | grep chrome
kill -9 1234
```

### 🎤 Viva
**Q:** `kill` আর `kill -9`-এর পার্থক্য?
**Ans:** সাধারণ `kill` (signal 15) process-কে ঠিকভাবে বন্ধ হওয়ার সুযোগ দেয়; `kill -9` (SIGKILL) জোর করে সাথে সাথে বন্ধ করে।
**Q:** PID কী?
**Ans:** Process ID — প্রতিটা চলমান process-এর unique নম্বর।

---
---

# 🟢 Linux 4 : User & System Info (⭐⭐⭐)

| Command | কাজ |
|---------|-----|
| `whoami` | বর্তমান user-এর নাম |
| `who` | কে কে login করে আছে |
| `sudo command` | admin (root) হিসেবে চালানো |
| `passwd` | password পরিবর্তন |
| `date` | তারিখ ও সময় |
| `uname -a` | system/kernel তথ্য |
| `df -h` | disk space |
| `free -h` | RAM ব্যবহার |
| `history` | আগের command তালিকা |

### 🎤 Viva
**Q:** `sudo` কী?
**Ans:** Super User DO — সাধারণ user-কে সাময়িকভাবে root/admin অধিকার দিয়ে command চালাতে দেয়।
**Q:** Root user কে?
**Ans:** Linux-এর super admin, যার সব কিছুতে full access আছে।

---
---

# 🟢 Linux 5 : Searching & Text (⭐⭐⭐⭐)

| Command | কাজ |
|---------|-----|
| `grep "word" file` | file-এ শব্দ খোঁজে |
| `find /path -name file` | file খোঁজে |
| `wc -l file` | line সংখ্যা গোনে |
| `head file` | শুরুর কয়েক line |
| `tail file` | শেষের কয়েক line (`tail -f` live log) |
| `sort file` | সাজায় |
| `\|` (pipe) | এক command-এর output আরেকটায় পাঠায় |
| `>` | output file-এ লেখে |

### Example
```bash
grep "error" log.txt
ps -ef | grep java
cat names.txt | sort
```

### 🎤 Viva
**Q:** Pipe (`|`) কী করে?
**Ans:** একটা command-এর output-কে পরের command-এর input হিসেবে পাঠায়।
**Q:** `>` আর `>>`-এর পার্থক্য?
**Ans:** `>` আগের content মুছে নতুন লেখে; `>>` আগেরটা রেখে শেষে যোগ করে।

---
---

# 🟢 Linux 6 : Networking Basics (⭐⭐⭐)

| Command | কাজ |
|---------|-----|
| `ping host` | connection test |
| `ifconfig` / `ip a` | IP address দেখায় |
| `netstat` | network connection/port |
| `wget url` | file download |
| `curl url` | data fetch |

### 🎤 Viva
**Q:** `ping` কী কাজে লাগে?
**Ans:** কোনো server/host-এর সাথে network connection আছে কিনা টেস্ট করতে।

---

## 🎤 Linux — Top 10 Viva/MCQ (must know)
1. **`rm` vs `rmdir`** — পার্থক্য
2. **`chmod 777`** মানে কী
3. **`chmod` vs `chown`**
4. **`kill` vs `kill -9`**
5. **`sudo`** কী, Root user কে
6. **Pipe (`|`)** এর কাজ
7. **`>` vs `>>`**
8. **`ls -l` vs `ls -a`**
9. **Absolute path vs Relative path**
10. **Linux কেন Windows-এর চেয়ে server-এ জনপ্রিয়** → free, open-source, secure, stable

---

## 🔥 Linux One-Line Cheat
```
File     → ls, cd, pwd, mkdir, rm, cp, mv, cat, touch
Permission → chmod, chown   (7=rwx, 6=rw-, 5=r-x, 4=r--)
Process  → ps, top, kill, kill -9
System   → whoami, sudo, df -h, free -h, uname -a
Text     → grep, find, wc, head, tail, sort
Network  → ping, ifconfig, netstat, wget, curl
```

---

> ✅ **শেষ কথা:** Linux-এ command মুখস্থ না করে **নিজে terminal-এ চালিয়ে** শিখবে (Ubuntu/online Linux terminal)। Permission (chmod), Process (kill), আর basic command — এই তিনটা ভালো পারলে Linux অংশে confident থাকবে। Best of luck! 🚀

[[#📖 Summary / Index — এখানে click করো|⬆️ Index-এ ফিরে যাও]]

---
---

<a id="oop"></a>

# 🟪 PART D : OOP (Object Oriented Programming)

> Aptitude/Written test-এ OOP থেকে বেশিরভাগ প্রশ্ন **theory + MCQ + ছোট difference** আকারে আসে।
> এই section-এ থাকবে: **Concept → সহজ ব্যাখ্যা → Example → MCQ/Viva**

---

## 📌 OOP Topic Plan

| # | Topic | Priority |
|---|-------|----------|
| 1 | Class & Object | ⭐⭐⭐⭐⭐ |
| 2 | 4 Pillars (Encapsulation, Inheritance, Polymorphism, Abstraction) | ⭐⭐⭐⭐⭐ |
| 3 | Constructor & Destructor | ⭐⭐⭐⭐ |
| 4 | Access Specifiers | ⭐⭐⭐⭐ |
| 5 | Overloading vs Overriding | ⭐⭐⭐⭐⭐ |
| 6 | OOP vs Procedural | ⭐⭐⭐ |

---
---

# 🟢 OOP 1 : Class & Object (⭐⭐⭐⭐⭐)

- **Class:** একটা blueprint / template (design)। যেমন — "Car" একটা class।
- **Object:** class-এর বাস্তব instance (actual জিনিস)। যেমন — একটা নির্দিষ্ট Toyota গাড়ি।

### Example (C++)
```cpp
#include <iostream>
using namespace std;

class Car {
public:
    string brand;
    int speed;

    void show() {
        cout << brand << " runs at " << speed << " km/h" << endl;
    }
};

int main() {
    Car car1;              // object
    car1.brand = "Toyota";
    car1.speed = 120;
    car1.show();
    return 0;
}
```

### 🎤 Viva
**Q:** Class আর Object-এর পার্থক্য?
**Ans:** Class হলো design/blueprint (memory নেয় না); Object হলো তার বাস্তব instance (memory নেয়)।

---
---

# 🟢 OOP 2 : 4 Pillars of OOP (⭐⭐⭐⭐⭐ — সবচেয়ে বেশি আসে)

| Pillar | সহজ মানে | উদাহরণ |
|--------|----------|--------|
| **Encapsulation** | data + method একসাথে বেঁধে রাখা, বাইরে থেকে সুরক্ষিত | private variable + getter/setter |
| **Inheritance** | এক class-এর property আরেক class-এ পাওয়া | `Dog` inherits `Animal` |
| **Polymorphism** | একই নাম, ভিন্ন আচরণ | `area()` circle ও square-এ ভিন্ন |
| **Abstraction** | শুধু দরকারি অংশ দেখানো, ভিতরের জটিলতা লুকানো | গাড়ির steering (ভিতরের engine লুকানো) |

### Encapsulation Example
```cpp
class Account {
private:
    int balance;          // বাইরে থেকে সরাসরি access করা যাবে না
public:
    void setBalance(int b) { balance = b; }
    int getBalance() { return balance; }
};
```

### Inheritance Example
```cpp
class Animal {
public:
    void eat() { cout << "Eating..."; }
};

class Dog : public Animal {   // Animal থেকে inherit
public:
    void bark() { cout << "Barking..."; }
};
```

### 🎤 Viva
**Q:** Abstraction আর Encapsulation-এর পার্থক্য?
**Ans:** **Abstraction** = কী দেখানো হবে তা ঠিক করা (ভিতরের জটিলতা লুকানো)। **Encapsulation** = data-কে বেঁধে সুরক্ষিত রাখা (private + getter/setter)।

---
---

# 🟢 OOP 3 : Constructor & Destructor (⭐⭐⭐⭐)

- **Constructor:** object তৈরি হলে **স্বয়ংক্রিয়ভাবে** call হয়; সাধারণত value initialize করে। নাম = class-এর নাম, return type নেই।
- **Destructor:** object ধ্বংস হলে call হয়; memory পরিষ্কার করে। নামের আগে `~`।

### Example
```cpp
class Student {
public:
    Student() {                       // Constructor
        cout << "Object created" << endl;
    }
    ~Student() {                      // Destructor
        cout << "Object destroyed" << endl;
    }
};
```

### 🎤 Viva
**Q:** Constructor-এর return type কী?
**Ans:** কোনো return type নেই (`void`ও নয়)।
**Q:** Constructor overload করা যায়?
**Ans:** হ্যাঁ — ভিন্ন parameter দিয়ে একাধিক constructor রাখা যায় (Constructor Overloading)।

---
---

# 🟢 OOP 4 : Access Specifiers (⭐⭐⭐⭐)

| Specifier | কোথা থেকে access করা যায় |
|-----------|--------------------------|
| **public** | সব জায়গা থেকে |
| **private** | শুধু নিজের class-এর ভিতরে |
| **protected** | নিজের class + যে class inherit করে |

### 🎤 Viva
**Q:** Default-এ class-এর member কোন specifier হয়?
**Ans:** C++-এ **private** (struct-এ public)।

---
---

# 🟢 OOP 5 : Overloading vs Overriding (⭐⭐⭐⭐⭐ — খুব common)

| | **Overloading** | **Overriding** |
|--|-----------------|----------------|
| কী | একই নাম, ভিন্ন parameter | parent-এর method child-এ নতুন করে লেখা |
| কখন ঠিক হয় | Compile time (Static Polymorphism) | Run time (Dynamic Polymorphism) |
| Inheritance | লাগে না | লাগে |
| Parameter | ভিন্ন হতে হবে | একই থাকে |

### Overloading Example (একই নাম, ভিন্ন parameter)
```cpp
int add(int a, int b) { return a + b; }
int add(int a, int b, int c) { return a + b + c; }
```

### Overriding Example (parent method নতুন করে লেখা)
```cpp
class Shape {
public:
    virtual void area() { cout << "Shape area"; }
};
class Circle : public Shape {
public:
    void area() { cout << "Circle area"; }   // override
};
```

### 🎤 Viva
**Q:** Compile-time vs Run-time Polymorphism?
**Ans:** Compile-time = Overloading (আগেই ঠিক হয়); Run-time = Overriding (virtual function দিয়ে চলাকালীন ঠিক হয়)।

---
---

# 🟢 OOP 6 : OOP vs Procedural (⭐⭐⭐)

| | **Procedural (C)** | **OOP (C++/Java)** |
|--|--------------------|--------------------|
| ভিত্তি | function | object |
| data | আলাদা, unprotected | class-এ বাঁধা, protected |
| approach | top-down | bottom-up |
| reuse | কম | Inheritance দিয়ে বেশি |
| উদাহরণ | C | C++, Java, Python |

---

## 🎤 OOP — Top 10 MCQ/Viva (must know)
1. **Class vs Object**
2. **4 Pillars কী কী** (Encapsulation, Inheritance, Polymorphism, Abstraction)
3. **Abstraction vs Encapsulation**
4. **Overloading vs Overriding**
5. **Compile-time vs Run-time Polymorphism**
6. **Constructor vs Destructor**
7. **public / private / protected** পার্থক্য
8. **Inheritance-এর প্রকার** (Single, Multiple, Multilevel, Hierarchical, Hybrid)
9. **Virtual function** কেন দরকার → Run-time overriding-এর জন্য
10. **OOP vs Procedural** পার্থক্য

---

## 🔥 OOP One-Line Cheat
```
Class      → blueprint       | Object → instance
4 Pillars  → Encapsulation, Inheritance, Polymorphism, Abstraction
Constructor→ auto-call, no return type, initialize
Overload   → same name, diff parameter  (Compile-time)
Override   → parent method rewrite       (Run-time, needs inheritance)
Access     → public(all), private(self), protected(self+child)
```

---

> ✅ **শেষ কথা:** OOP-এ **4 Pillar** আর **Overloading vs Overriding** — এই দুইটা perfect করলে বেশিরভাগ MCQ/Viva-তে উত্তর দিতে পারবে। উদাহরণ দিয়ে মনে রাখবে (Car = class, Toyota = object)। Best of luck! 🚀

[[#📖 Summary / Index — এখানে click করো|⬆️ Index-এ ফিরে যাও]]

---
---

<a id="networking"></a>

# 🌐 PART E : NETWORKING

> Aptitude Test/Viva-তে Networking থেকে সাধারণত **OSI Model, IP Address, TCP vs UDP, Protocol/Port** নিয়ে প্রশ্ন আসে।
> এই section-এ থাকবে: **Concept → সহজ ব্যাখ্যা → Table → MCQ/Viva**

---

## 📌 Networking Topic Plan

| # | Topic | Priority |
|---|-------|----------|
| 1 | Network Basics + Types (LAN/MAN/WAN) | ⭐⭐⭐ |
| 2 | OSI Model (7 Layer) | ⭐⭐⭐⭐⭐ |
| 3 | TCP/IP Model | ⭐⭐⭐⭐ |
| 4 | IP Address + Subnet | ⭐⭐⭐⭐⭐ |
| 5 | TCP vs UDP + Protocols & Ports | ⭐⭐⭐⭐⭐ |
| 6 | Devices + Topology | ⭐⭐⭐ |
| 7 | 🧪 Cisco Packet Tracer Lab (Practical) | ⭐⭐⭐⭐ |

---
---

# 🟢 Net 1 : Network Basics + Types (⭐⭐⭐)

- **Network:** দুই বা ততোধিক computer একসাথে যুক্ত হয়ে data share করা।

| Type | পূর্ণরূপ | পরিসর (Area) |
|------|----------|--------------|
| **LAN** | Local Area Network | ছোট (এক অফিস/বাসা) |
| **MAN** | Metropolitan Area Network | এক শহর |
| **WAN** | Wide Area Network | দেশ/বিশ্ব (Internet একটা WAN) |

### 🎤 Viva
**Q:** Internet কোন ধরনের network?
**Ans:** সবচেয়ে বড় **WAN**।

---
---

# 🟢 Net 2 : OSI Model — 7 Layer (⭐⭐⭐⭐⭐ সবচেয়ে বেশি আসে)

| # | Layer | কাজ (সহজভাবে) |
|---|-------|----------------|
| 7 | **Application** | User-এর সাথে যোগাযোগ (HTTP, FTP, SMTP) |
| 6 | **Presentation** | Encryption, data format, compression |
| 5 | **Session** | Connection শুরু/শেষ নিয়ন্ত্রণ |
| 4 | **Transport** | নির্ভরযোগ্য delivery (TCP/UDP), port |
| 3 | **Network** | Routing + IP address |
| 2 | **Data Link** | MAC address, frame |
| 1 | **Physical** | Cable, signal, bits (0/1) |

> 🧠 **মনে রাখার টোটকা (উপর→নিচ):** **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing

### 🎤 Viva
**Q:** OSI-তে কয়টা layer আর IP address কোন layer-এ?
**Ans:** ৭টা layer; IP address **Network layer (Layer 3)**-এ।
**Q:** MAC address কোন layer-এ?
**Ans:** **Data Link layer (Layer 2)**।

---
---

# 🟢 Net 3 : TCP/IP Model (⭐⭐⭐⭐)

OSI-এর ব্যবহারিক (practical) সংস্করণ — **4 Layer**:

| TCP/IP Layer | OSI-এর সাথে মিল |
|--------------|------------------|
| Application | Application + Presentation + Session |
| Transport | Transport |
| Internet | Network |
| Network Access | Data Link + Physical |

### 🎤 Viva
**Q:** OSI vs TCP/IP পার্থক্য?
**Ans:** OSI-তে ৭ layer (theoretical model); TCP/IP-তে ৪ layer (বাস্তবে ব্যবহৃত)।

---
---

# 🟢 Net 4 : IP Address + Subnet (⭐⭐⭐⭐⭐)

- **IP Address:** network-এ প্রতিটা device-এর unique পরিচয়।
- **IPv4:** ৩২ bit (যেমন `192.168.0.1`), ৪ ভাগে বিভক্ত (0–255)।
- **IPv6:** ১২৮ bit (অনেক বেশি address)।

### IP Class
| Class | Range (প্রথম octet) | ব্যবহার |
|-------|---------------------|---------|
| A | 1 – 126 | বড় network |
| B | 128 – 191 | মাঝারি |
| C | 192 – 223 | ছোট network |

- **Private IP:** `192.168.x.x`, `10.x.x.x` (internal, internet-এ যায় না)।
- **Public IP:** internet-এ ব্যবহৃত।
- **Subnet Mask:** network আর host অংশ আলাদা করে (যেমন `255.255.255.0`)।

### 🎤 Viva
**Q:** IPv4 কত bit?
**Ans:** ৩২ bit।
**Q:** `127.0.0.1` কী?
**Ans:** **Loopback / localhost** — নিজের machine-কেই বোঝায়।

---
---

# 🟢 Net 5 : TCP vs UDP + Protocols & Ports (⭐⭐⭐⭐⭐)

### TCP vs UDP
| | **TCP** | **UDP** |
|--|---------|---------|
| Connection | Connection-oriented | Connectionless |
| নির্ভরযোগ্যতা | নির্ভরযোগ্য (data হারায় না) | কম নির্ভরযোগ্য |
| গতি | ধীর | দ্রুত |
| ব্যবহার | Web, Email, File | Video call, Streaming, Game |

### গুরুত্বপূর্ণ Protocol ও Port
| Protocol | কাজ | Port |
|----------|-----|------|
| HTTP | Web page | 80 |
| HTTPS | Secure web | 443 |
| FTP | File transfer | 21 |
| SMTP | Email পাঠানো | 25 |
| DNS | Domain → IP | 53 |
| SSH | Secure remote login | 22 |

### 🎤 Viva
**Q:** DNS-এর কাজ কী?
**Ans:** Domain name (যেমন google.com) কে IP address-এ রূপান্তর করে।
**Q:** HTTP vs HTTPS?
**Ans:** HTTPS = HTTP + SSL/TLS encryption (নিরাপদ), port 443।

---
---

# 🟢 Net 6 : Devices + Topology (⭐⭐⭐)

### Devices
| Device | কাজ |
|--------|-----|
| **Hub** | সব port-এ data পাঠায় (বুদ্ধিহীন) |
| **Switch** | নির্দিষ্ট device-এ data পাঠায় (MAC অনুযায়ী) |
| **Router** | ভিন্ন network যুক্ত করে (IP অনুযায়ী route) |
| **Modem** | Digital ↔ Analog signal রূপান্তর |

### Topology (network-এর গঠন)
Star, Bus, Ring, Mesh — যেভাবে device গুলো সংযুক্ত থাকে।

### 🎤 Viva
**Q:** Hub vs Switch?
**Ans:** Hub সব device-এ data পাঠায় (bandwidth নষ্ট); Switch শুধু নির্দিষ্ট device-এ পাঠায় (efficient)।
**Q:** Router-এর কাজ?
**Ans:** দুই বা ততোধিক ভিন্ন network-কে যুক্ত করে data route করা।

---
---

# 🧪 Net 7 : Cisco Packet Tracer Lab (Practical) (⭐⭐⭐⭐)

> **Cisco Packet Tracer** একটা free simulator — এখানে বাস্তব router/switch/PC ছাড়াই network বানিয়ে test করা যায়। Lab exam-এ সাধারণত এই কাজগুলো দিতে পারে।

## 🔌 Cable কোনটা কখন (খুব জিজ্ঞেস করে)
| Connection | Cable |
|-----------|-------|
| PC ↔ Switch | **Straight-through** |
| Switch ↔ Router | **Straight-through** |
| PC ↔ PC | **Crossover** |
| Switch ↔ Switch | **Crossover** |
| PC ↔ Router (সরাসরি) | **Crossover** |
| Router console (config) | **Console cable** (নীল) |

> 🧠 নিয়ম: **একই ধরনের device** (PC-PC, Switch-Switch) = Crossover; **ভিন্ন ধরনের** = Straight-through।

---

## 🧪 Lab 1 : Simple LAN (2 PC + 1 Switch) — সবচেয়ে common

**লক্ষ্য:** দুইটা PC একটা switch দিয়ে যুক্ত করে ping করা।

### ধাপ
1. Packet Tracer খুলে **2টা PC** + **1টা Switch** টেনে আনো।
2. **Copper Straight-through** cable দিয়ে PC ↔ Switch যুক্ত করো।
3. প্রতিটা PC-তে IP বসাও: **PC → Desktop → IP Configuration**
   - PC0 → IP `192.168.1.10`, Subnet `255.255.255.0`
   - PC1 → IP `192.168.1.20`, Subnet `255.255.255.0`
4. Test: **PC0 → Desktop → Command Prompt** এ লেখো:
   ```
   ping 192.168.1.20
   ```
5. **Reply আসলে ✅ connection সফল।**

### ⚠️ Common Problem
- **"Request timed out"** → দুই PC ভিন্ন subnet-এ আছে, অথবা ভুল cable, অথবা IP বসানো হয়নি।

---

## 🧪 Lab 2 : দুইটা ভিন্ন Network যুক্ত করা (Router দিয়ে)

**লক্ষ্য:** `192.168.1.0` আর `192.168.2.0` — দুই network একটা router দিয়ে যুক্ত করা।

### Topology
```
PC0 ── Switch0 ── Router (G0/0 | G0/1) ── Switch1 ── PC1
   Network 1: 192.168.1.0      Network 2: 192.168.2.0
```

### Router CLI Config (Packet Tracer → Router → CLI)
```
Router> enable
Router# configure terminal

Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit

Router(config)# interface gigabitEthernet 0/1
Router(config-if)# ip address 192.168.2.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# exit

Router# write memory        ! config save করা
```

### PC Config (Gateway অবশ্যই দিতে হবে!)
| Device | IP | Subnet | **Default Gateway** |
|--------|----|--------|---------------------|
| PC0 | 192.168.1.10 | 255.255.255.0 | **192.168.1.1** |
| PC1 | 192.168.2.10 | 255.255.255.0 | **192.168.2.1** |

### Test
```
PC0> ping 192.168.2.10
```
Reply আসলে দুই network সফলভাবে যুক্ত হয়েছে ✅

### ⚠️ Common Problem
- **Gateway না দিলে** এক network থেকে আরেক network-এ ping যাবে না।
- Interface-এ **`no shutdown`** না দিলে port বন্ধ থাকবে (লাল থাকবে)।

---

## 🔑 জরুরি Router/Switch CLI Command
| Command | কাজ |
|---------|-----|
| `enable` | privileged mode-এ ঢোকা |
| `configure terminal` | config mode |
| `interface g0/0` | নির্দিষ্ট interface select |
| `ip address <ip> <mask>` | IP বসানো |
| `no shutdown` | port চালু করা |
| `hostname R1` | device-এর নাম দেওয়া |
| `show ip interface brief` | সব interface-এর status/IP দেখা |
| `show running-config` | বর্তমান config দেখা |
| `write memory` / `copy run start` | config save |

---

## 🎤 Lab Viva (practical প্রশ্ন)
**Q:** PC-PC সরাসরি যুক্ত করতে কোন cable?
**Ans:** **Crossover** cable।
**Q:** `no shutdown` কেন দরকার?
**Ans:** Router-এর interface default-এ বন্ধ থাকে; `no shutdown` দিয়ে চালু করতে হয়।
**Q:** Default Gateway কী?
**Ans:** নিজের network-এর বাইরে যেতে হলে যে router-এর IP দিয়ে data বের হয় — সেটাই gateway।
**Q:** দুই ভিন্ন network-এর মধ্যে যোগাযোগ কে করায়?
**Ans:** **Router**।
**Q:** `ping` reply না এলে প্রথমে কী দেখবে?
**Ans:** IP/Subnet ঠিক আছে কিনা, cable ঠিক আছে কিনা, Gateway দেওয়া আছে কিনা, interface `no shutdown` করা আছে কিনা।

---

## 🔥 Packet Tracer One-Line Cheat
```
Cable   → same device = Crossover | different device = Straight-through
PC setup→ Desktop → IP Configuration (IP + Subnet + Gateway)
Test    → Desktop → Command Prompt → ping <ip>
Router  → enable → config t → interface g0/0 → ip address → no shutdown
Save    → write memory  (or  copy run start)
Check   → show ip interface brief
```

---
---

## 🎤 Networking — Top 10 MCQ/Viva (must know)
1. **OSI-তে কয়টা layer** + মনে রাখার টোটকা
2. **IP address কোন layer** (Network/L3), **MAC কোন layer** (Data Link/L2)
3. **TCP vs UDP**
4. **IPv4 vs IPv6** (32 bit vs 128 bit)
5. **HTTP vs HTTPS** (port 80 vs 443)
6. **DNS-এর কাজ**
7. **Hub vs Switch vs Router**
8. **`127.0.0.1`** = localhost
9. **LAN vs WAN**
10. **Public vs Private IP**

---

## 🔥 Networking One-Line Cheat
```
OSI (7)   → Application, Presentation, Session, Transport, Network, Data Link, Physical
TCP/IP(4) → Application, Transport, Internet, Network Access
IP        → IPv4 (32bit), IPv6 (128bit) | 127.0.0.1 = localhost
TCP       → reliable, slow (web/email) | UDP → fast, unreliable (video/game)
Ports     → HTTP 80, HTTPS 443, FTP 21, SMTP 25, DNS 53, SSH 22
Device    → Hub(all), Switch(MAC), Router(IP), Modem(convert)
```

---

> ✅ **শেষ কথা:** Networking-এ **OSI 7 Layer**, **TCP vs UDP**, আর **Protocol/Port** — এই তিনটা ভালো করে মনে রাখলে বেশিরভাগ Viva/MCQ কভার হয়ে যাবে। Best of luck! 🚀

[[#📖 Summary / Index — এখানে click করো|⬆️ Index-এ ফিরে যাও]]
