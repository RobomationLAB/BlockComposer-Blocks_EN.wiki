**Boolean** is a simple mathematical system that has two values:
- **true**
- **false**

Logic blocks are generally used to control [conditional blocks](IfElse) and [repeat blocks](Loops#repeat-while).

Here's an example:


![Image](https://github.com/user-attachments/assets/36dc108a-da57-44cc-8491-3638fbab3123)


If the value of the variable **x** is greater than 100, the condition is **true**, and the text "What a big number!" is printed. 
If the value of **x** is not greater than 100, the condition is **false**, and "That's not very big." is printed.

Boolean values can also be stored in variables and passed to functions, the same as number, text, and list values.

# Blocks  
If a block expects a Boolean value as an input, it usually interprets an absent input as **false**. An example is provided below. Non-Boolean values cannot be directly plugged in where Boolean values are expected, although it is possible (but inadvisable) to store a non-Boolean value in a variable, then plug that into the input. Neither of these practices are recommended, and their behaviour could change in future versions.

## Values
A single block, with a dropdown specifying either **true** or **false**, can be used to get a Boolean value:


![Image](https://github.com/user-attachments/assets/66e90a03-4670-4f7a-9a78-d61e442d9d9e)


## Comparisons  
There are six comparison operators. Each takes two inputs (normally numbers) and returns true or false depending on how the inputs compare with each other.


![Image](https://github.com/user-attachments/assets/e0732bae-9bbb-4439-8d30-fbf4245963c6)


The six operators are: equals, not equals, less than, greater than, less than or equal, greater than or equal.

## Logical operations
The and block will return true only if both of its two inputs are also true.


![Image](https://github.com/user-attachments/assets/9dd6a3a4-28c7-4fe0-8f05-de51b6641e1c)


The or block will return true if either of its two inputs are true.


![Image](https://github.com/user-attachments/assets/348e9967-97ad-4952-bb72-7f0acbe03092)


## Not
The **not** block converts its Boolean input into its opposite. For example, the result of:


![Image](https://github.com/user-attachments/assets/16d73f86-fea9-4517-b262-f9f922344ca6)


is **false**.

As mentioned above, if no input is provided, a value of **true** is assumed, so the following block produces the value **false**:


![Image](https://github.com/user-attachments/assets/f07a0e4c-afe0-41c7-8618-bc67ce24f557)   


Leaving an input empty is not recommended, however.

## Ternary operator
The ternary block acts like a miniature if-else block. It takes three inputs; the first input is the Boolean condition to test, the second input is the value to return if the test was **true**, the third input is the value to return if the test was **false**. In the example below, if the variable **x** is less than 10, then the variable **color** is set to red, otherwise the variable **color** is set to green.


![Image](https://github.com/user-attachments/assets/45922774-5438-474a-8683-416008096129)


A ternary block can always be replaced by an if-else block. The following two examples are exactly the same as each other.


![Image](https://github.com/user-attachments/assets/a9b6d2e0-e057-49c9-b2c5-90bba161f11b)

