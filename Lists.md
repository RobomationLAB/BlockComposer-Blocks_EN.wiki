As in everyday speech, a list in Block Composer is an ordered collection of items, such as a "to do" list or a "shopping list". Items in a list may be of any type, and the same value may appear more than once in a list.

# List Creation

## Create empty list
The simplest list is the empty list, which is created with the **create empty list** block:


![Image](https://github.com/user-attachments/assets/56917628-7672-4318-824e-2e873ac49a34)


## Create list with

### Basic usage
The **create list with** block allows one to specify the initial values in a new list. In this example, a list of words is being created and placed in a variable named **letters**:


![Image](https://github.com/user-attachments/assets/4ad526c3-6a0e-4642-be0d-ac95b194f3a8)


For this document, we'll denote this list as ["alpha", "beta", "gamma"]. The variables defined in this section will be used in examples further down.

This shows the creation of a list of numbers:


![Image](https://github.com/user-attachments/assets/e11c7829-774e-4782-b69c-198af2d649d3)


This creates a list of colors:


![Image](https://github.com/user-attachments/assets/ea579f41-8359-411a-87b4-b7c791010068)


It is less common, but possible, to create a list with values of different types:


![Image](https://github.com/user-attachments/assets/4d995400-769d-4817-9853-5206942997f8)


### Changing number of inputs
To change the number of inputs, click on the gear icon. This opens a new window. You can then drag **item** sublocks from the left side of the window into the **list** block on the right side to add a new input, as shown:


![Image](https://github.com/user-attachments/assets/571d84ef-3588-42d1-aaf0-afee2b5e4c93)


The new item can be added anywhere. Similarly, unwanted **item** subblocks can be dragged off the **list** block to the left.

## Create list with item
The **create list with item** block lets you create a list that has the specified number of copies of an item. For example, the following blocks set the variable **words** to the list containing ["very", "very", "very"].


![Image](https://github.com/user-attachments/assets/f5ab5401-8481-42fc-be8e-b695c7916e3a)


# Checking a List's Length

## Is empty
The value of an **is empty** block is **true** if its input is the empty list and **false** if it is anything else (including a non-list). IS THIS TRUE? The value of the following blocks would be **false** because the variable **colors** is not empty: it has three items.


![Image](https://github.com/user-attachments/assets/2cc6af69-109f-469d-9d05-d1185d170fc0)


Note the similarity to the ["is empty" block for text](Text#checking-for-empty-text).

## Length of
The value of the **length of** block is the number of elements in the list used as an input. For example, the value of the following blocks would be 3 because colour has three items.


![Image](https://github.com/user-attachments/assets/bf3eff1b-be8e-47d6-9a7f-a0460ba3eb6d)


Note that the **length of** block tells you how many items are in the list, not how many different items are in it. For example, the following has the value 3, even though **words** consists of three copies of the same text (["very", "very", "very"]).


![Image](https://github.com/user-attachments/assets/3a0b84d9-5a74-4f91-8e16-4a624dee3cf8)


Note the similarity to the ["length of" block for text](Text#text-length).

# Finding Items in a List
These blocks find the position of an item in a list. For example, the following has a value of 1 because the first appearance of "very" is as the beginning of the **words** list (["very", "very", "very"]).


![Image](https://github.com/user-attachments/assets/fadfa09c-b302-4cb5-a734-32448e534274)


The result of the following is 3 because the last appearance of "very" in **words** is in position 3.


![Image](https://github.com/user-attachments/assets/97465aa3-50d5-40a0-81ae-fd8e495c19be)


If the item is nowhere in the list, the result is in the value 0, as in this example:


![Image](https://github.com/user-attachments/assets/bf1c42d0-55ce-40ec-bd22-fb77f3570dc5)


These blocks are analogous to [the ones for finding letters in text](Text#finding-text).

# Getting Items from a List

## Getting a single item
Recall the definition of the list **colors**:


![Image](https://github.com/user-attachments/assets/ea579f41-8359-411a-87b4-b7c791010068)


The following block gets the colour blue because it is the second element in the list (counting from the beginning on the left):


![Image](https://github.com/user-attachments/assets/2853305a-31c7-465e-b649-a0ee9914799e)


This gets green because it is the second element counting from the right end: 


![Image](https://github.com/user-attachments/assets/73f264bc-3d58-4186-b8f1-4c14c050c327)


This gets the first element, red:


![Image](https://github.com/user-attachments/assets/e2a7ab29-1c75-45b0-8741-d8de3b0f02d4)


This gets the last element, yellow:


![Image](https://github.com/user-attachments/assets/f7335515-3991-4b70-aff0-9df82b952b61)


This randomly selects an item from the list, returning any of red, blue, green, or yellow with equal likelihood.


![Image](https://github.com/user-attachments/assets/2743ee37-d64f-4088-a656-854273a8c806)


### Getting and removing an item
A dropdown menu on the **in list ... get** block changes it to **in list ... get and remove**, which provides the same otuput but also modifies the original list:


![Image](https://github.com/user-attachments/assets/4890f022-c2e5-4498-9a51-f5464fbf3d0a)


This example sets the variable **first letter** to ["alpha"] and leaves **letters** as: ["beta", "gamma"].


![Image](https://github.com/user-attachments/assets/40069364-b69e-4f1a-b48a-086989010da0)


### Removing an item
Selecting "remove" on the dropdown causes the plug on the left of the block to disappear:


![Image](https://github.com/user-attachments/assets/c595482f-8e52-4549-9fc8-5d0e9a9c805f)


This removes the first item from **letters**.

## Getting a sublist
The **in list ... get sublist** block is similar to the **in list ... get** block except that it extracts a sublist, rather than an individual item. There are several options for how the start and end of the sublist can be specified:


![Image](https://github.com/user-attachments/assets/d0f08b7e-3de8-47f1-b22e-60dcc70902de)

![Image](https://github.com/user-attachments/assets/7ccdd4f9-2dec-4f6c-a23b-7934510590fa)


In this example, a new list **first letters** is created. This new list has two elements: ["alpha", "beta"].


![Image](https://github.com/user-attachments/assets/f53604d4-183e-4526-b2a9-f0a0c13265b2)


Note that this block does not modify the original list.

# Adding Items to a List

## In list ... set
The **in list ... set** block replaces the item at a specified location in a list with a different item.


![Image](https://github.com/user-attachments/assets/21ebbe93-59ea-4cef-99d3-ec888b31d95a)


For the meaning of each of the dropdown options, see the [previous section](Lists#getting-items-from-a-list).

The following example does two things:
1. The list **words** is created with 3 items: ["very", "very", "very"].
2. The third item in the list is replaced by "good". The new value of **words** is ["very", "very", "good"].


![Image](https://github.com/user-attachments/assets/5988f071-b6a7-4586-b389-5ee36523df5a)


## In list ... insert at
The **in list ... insert at** block is obtained by using the dropdown menu on the **in list ... set** block:


![Image](https://github.com/user-attachments/assets/f6daa31b-2a75-41b9-8d48-e10e2e9fcd39)


It inserts a new item into the list at the specified location, before the item previously at that location. The following example (built on an earlier one) does three things:
1. The list words is created with 3 items: ["very", "very", "very"].
2. The third item in the list is replaced by "good". The new value of words is ["very", "very", "good"].
3. The word "you're" is inserted at the beginning of the list. The final value of words is ["You're", "very", "very", "good"].


![Image](https://github.com/user-attachments/assets/afe962b2-53fc-45a3-b626-80d0ef8c974e)  

# Replace value and return list
The **in list ... get list replace ... to** block replaces the item at the specified index with another item and return the entire list.

<img width="533" height="221" alt="" src="https://github.com/user-attachments/assets/fd48475c-8467-49e6-9384-5ff8e4b5c5fa" />  

For the meaning of each of the dropdown options, see the [previous section](Lists#getting-items-from-a-list).  
  
The following example does three things:
1. The list **words** is created with 3 items: ["very", "very", "very"].
2. The new list of which third item in the list is replaced to "good" is returned, and assigns the list to a new variable **list**.
3. The value of **list** is ["very", "very", "good"]. The value of **words** does not change.
   
<img width="648" height="105" alt="" src="https://github.com/user-attachments/assets/2f8eae85-975b-4846-96bf-28bf43ff445e" />    


# Splitting strings and joining lists

## Make list from text
The **make list from text** block splits the given text into pieces using a delimiter:


![Image](https://github.com/user-attachments/assets/6768df8d-9b6f-4e13-8f0b-d8cff8c727cf)


In the above example, a new list is returned containing three pieces of text: "311", "555", and "2368".

## Make text from list
The make text from list block joins a list into a single text using a delimiter:


![Image](https://github.com/user-attachments/assets/4a5fb395-aadd-4267-8592-28362cfc7fa9)


In the above example, a new text is returned with the value: "311-555-2368".

# List Order  
A block that allows you to change the order of list elements.  

## Sort
A **sort block** that arranges list elements based on a chosen criterion.
Lists can be sorted numerically or alphabetically, and you can choose between ascending and descending order.
Additionally, when sorting alphabetically, you can ignore case sensitivity.


![Image](https://github.com/user-attachments/assets/7378ccbe-2d4e-4399-9cd2-39e6b9be9cf8)

![Image](https://github.com/user-attachments/assets/9519da0c-9459-4b2f-9d6a-042ae1de2b95)


The example below sorts the `[gamma, beta, alpha]` list **in alphabetical ascending order** to create the `sortLetters` list.  


![Image](https://github.com/user-attachments/assets/b84bb689-e902-4fba-958c-534ba9e1b4cd)


The output is `[alpha, beta, gamma]`.  

## Reverse 
A block that **reverses the order** of list elements.  


![Image](https://github.com/user-attachments/assets/19d06ad1-5131-4d3d-aea1-923ae539e995)


The example below reverses the sorted `sortLetters` list to create a `[gamma, beta, alpha]` list.  


![Image](https://github.com/user-attachments/assets/38f2dcde-dbe7-4059-a7d3-09e8b75aadc3)


# Related Blocks

## Printing a list
The [print block](Text#printing-text) in the Text category can print lists. The result of the following program is the shown alert box:


![Image](https://github.com/user-attachments/assets/b49b7d15-072c-4ea4-aa4f-bea19866e567)


## Doing something for each item in a list
The [for-each block](Loops#for-each) in the Loops category performs an operation on every item in a list. For example, these blocks individually print each item in the list:


![Image](https://github.com/user-attachments/assets/013e815d-1dae-4811-aac2-c208770756fa)


This does not remove the items from the original list.

See also the examples of the [loop termination blocks](Loops#loop-termination-blocks).