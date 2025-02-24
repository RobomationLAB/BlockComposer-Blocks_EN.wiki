This document describes the functions and usage of various operation blocks. It introduces blocks that perform different mathematical operations, such as numerical calculations, list processing, probability, and angle computations.

# Blocks

## Numeric Value
A block that returns the **numeric value** entered. This block can be used to store specific numbers in variables or utilize them in other calculations.


![Image](https://github.com/user-attachments/assets/9abdded8-47bb-4303-808a-0e6bd5c5e90e)


## Array Creation and Operations
A block that creates an **array**. It returns an array containing the values entered inside `[]`.
You can create a list by entering the desired values inside `[]`, and strings must be enclosed in double quotes (`" "`).


![Image](https://github.com/user-attachments/assets/84367b69-9be4-4077-b99e-a9065dae4325)


The block above creates `["one", "two", 3]`, outputting `one`, `two`, and `3` in sequence.

## Basic Arithmetic Operations
A block that performs **arithmetic operations** (addition, subtraction, multiplication, division, and exponentiation) on two numerical values.


![Image](https://github.com/user-attachments/assets/52863bdd-97bd-4582-bec0-ad9d924a29dc)


The block above calculates `1 + 1`, returning `2`.

## Advanced Calculation

### Square Root
A block that returns the **square root** of an input number.


![Image](https://github.com/user-attachments/assets/5ae49cc8-aa9b-412e-9b56-2195a5c3a613)


This block calculates the square root of `9`, returning `3`.

### Absolute Value
A block that returns the **absolute value** of an input number.


![Image](https://github.com/user-attachments/assets/cf561915-42c8-4a80-8101-6f7a121f8783)


The block below returns `10`.

### Sign
A block that **reverses the sign** of an input number.


![Image](https://github.com/user-attachments/assets/007f67aa-e858-49fd-bb39-4079c5df784a)


The block below returns `-10`.

### Exponential and Logarithm Functions
A block that calculates **exponential and logarithm** values. It is used to compute powers of specific bases or logarithm values.


![Image](https://github.com/user-attachments/assets/965b6694-e0bb-4c2e-bcf5-ab80ec332b10)


## Remainder
A block that returns the **remainder** from the division of two numbers.


![Image](https://github.com/user-attachments/assets/f557bdff-7145-4232-b703-ec6abaeccb38)


## Trigonometric Functions
A block that calculates **trigonometric function** values, such as sine, cosine, and tangent.


![Image](https://github.com/user-attachments/assets/48053055-7f38-4b85-825e-ca20876a764e)


## Rounding (Ceiling, Floor, Round)
A block that performs rounding operations such as ceiling, floor, and rounding on an input number.


![Image](https://github.com/user-attachments/assets/72225739-a909-4aba-86a1-d8b1712e26ee)


## Special Numeric Values
A block that provides **mathematical constants** (such as π and e) and symbols needed for calculations.


![Image](https://github.com/user-attachments/assets/43c5ae9c-c7c2-4a96-9c34-3f809afca202)


## Numeric Conditions
A block that checks whether an input number meets specific conditions. It can determine whether a number is even, odd, prime, etc.
It evaluates whether the condition holds and returns **"true"** if satisfied or **"false"** if not.


![Image](https://github.com/user-attachments/assets/dd53f175-e24c-40c2-9288-1ea6fdcb4b71)


The example below checks whether `item` is even, displaying the message "It is even." if true.


![Image](https://github.com/user-attachments/assets/cc581772-4d83-443a-a6f9-b01405855293)


## List Operations
A block that performs various operations on **lists**.
It can compute the sum, minimum, maximum, average, median, mode, standard deviation, or a random item from a list.


![Image](https://github.com/user-attachments/assets/61a49362-abdb-4dc4-9a7c-89d3505bbbf3)


The block below calculates the sum of the list `[10, 20, 30]`, which results in `10 + 20 + 30 = 60`.


![Image](https://github.com/user-attachments/assets/5a1e674b-f82f-464d-ba49-eeef77387808)


## Range Limiting
A block that restricts an input value within a specific range.
- If the value is smaller than the minimum, it is adjusted to the minimum.
- If the value is larger than the maximum, it is adjusted to the maximum.


![Image](https://github.com/user-attachments/assets/416682f5-107c-4939-82ae-b1f118db653d)


If `item` is less than `1`, it returns `1`. If `item` is greater than `100`, it returns `100`. Values between `1` and `100` remain unchanged.

## Random Integer
A block that generates a **random integer** within a specified range.


![Image](https://github.com/user-attachments/assets/8a902f16-d3ba-44fb-ab32-415dbf8eb4ec)


This block generates an integer between `1` and `100`.

## Random Fraction
A block that generates a **random fraction** between `0` and `1`.


![Image](https://github.com/user-attachments/assets/9ebce36b-406c-4671-80e7-0b62f806d7ab)


## Angle
A block that calculates the angle formed between a given `(x, y)` coordinate and the origin `(0,0)`. It can be used to determine direction based on coordinate positions.


![Image](https://github.com/user-attachments/assets/d2bc97cd-3008-4334-9b4c-e6cdc4608f51)


For `(x, y) = (1,1)`, the result is `45 degrees`.
