A **function** is a collection of **blocks (commands)** that perform a specific task.  
By defining a function for repeatedly used operations, the code can be managed **more concisely and efficiently**.  

Functions have the following characteristics:  
- **Reusable**: Once defined, a function can be called multiple times.  
- **Input and Output**: It can take parameters (input values), process them, and return results (output values).  
- **Improved Code Readability**: It helps organize the program flow logically.  

# Function Blocks  
In block coding, **function blocks** allow users to define desired functionalities directly.  

## Function Definition Block 
A function definition block enables the creation of **a new function**.  
The example below demonstrates how to define a function named `func`.  


![Image](https://github.com/user-attachments/assets/1a8a0eac-3b88-4762-bbba-1d415dad0a6c)


## Functions with Parameters  
A function block includes a gear button, which allows users to **add parameters (input values).**  

- **Parameter** is **an input value passed to a function.**  


![Image](https://github.com/user-attachments/assets/64160751-7d55-43f9-b75f-bd1b0bd1ba6a)


**How to Set Parameters**  
1. Add the necessary variables (e.g., x, y) in the parameter block.  
2. Connect them to the parameter list on the right to create a function with parameters.  


![Image](https://github.com/user-attachments/assets/2b9c60b4-aa41-4056-9514-aa12d2f2b3d5)


A function named `xyFunction` is defined with parameters x and y, and these parameters can be used inside the function.  

## Calling a Function (Creating a User-Defined Function Block)  
When a function is defined, a **user-defined function block** is automatically created.  
This allows **predefined functions** to be called and executed.  

Below is an example of calling the previously created `xyFunction` function.  


![Image](https://github.com/user-attachments/assets/c2ed25fa-3511-48fc-90be-d1222fc0f281)  


Additionally, clicking the `?` icon allows users to **add comments** to the function, making it easier to understand.  

The image below shows an example of adding **comments** to a function.  


![Image](https://github.com/user-attachments/assets/616e914a-a3a5-42d7-90f5-007c17ca7976)


## Function Without Return Value  
A function without a return value performs a specific action but **does not return a value.**  

The following function prints "hello." This function only prints "hello" and does not return a specific value.  


![Image](https://github.com/user-attachments/assets/e61316c4-fc3d-415c-a67e-084610d4877c)


When executing the block below, `"hello"` is displayed on the screen.  



![Image](https://github.com/user-attachments/assets/000ce27b-588b-492b-9056-dcc8aec9f568)  


## Function with Return Value    
A function with a return value performs a specific task and **returns a result**, which can be used in other blocks.  

The following function returns the sum of two numbers. It takes parameters x and y as input and returns the result of x + y.


![Image](https://github.com/user-attachments/assets/a9be8112-3b81-4ca5-9afe-d2f0e70c5d4d)


The function can be called to store the result in the `result` variable and use it.  


![Image](https://github.com/user-attachments/assets/c9e6fdaa-73d4-4706-9ebb-bd94c8c7403f)


Function Execution Example (10 + 20 = 30 Returned)

`30` is displayed.  

## Block That Returns a Value Under Certain Conditions (If Return Block)   
This block **returns a value immediately when a specific condition is met** and terminates the function

This block can only be used **inside a function** and is disabled in other places. 
  

![Image](https://github.com/user-attachments/assets/e4ead4a8-5261-475e-bc30-dbfc6e374795)


The following function returns the sum of x and y, but if the sum is less than 0, it returns -1 instead.  


![Image](https://github.com/user-attachments/assets/a5030c45-c367-488c-98b1-a67e23244500)

![Image](https://github.com/user-attachments/assets/619f41e8-750c-4287-b876-00f19a117228)


-1 is displayed.