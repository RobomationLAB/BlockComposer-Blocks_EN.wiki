Examples of pieces of text are:
- "thing #1"
- "March 12, 2010"
- "" (the empty text)
 
Text can contain letters (which may be lower-case or upper-case), numbers, punctuation marks, other symbols, and blank spaces between words.

# Blocks

## Text creation
The following block creates the piece of text "hello" and stores it in the variable named greeting.


![Image](https://github.com/user-attachments/assets/292e6959-54d2-454b-92bd-5d201f63db60)


The **create text with** block combines (concatenates) the value of the greeting variable and the new text "world" to create the text "helloworld". Note that there is no space between them, since none was in either original text.


![Image](https://github.com/user-attachments/assets/9360d4a4-7dfc-4da3-a425-0f53035c9f6f)


To increase the number of text inputs, click on the gear icon, which changes the view to:


![Image](https://github.com/user-attachments/assets/e2bf8c15-cd4d-4ac5-bd5a-9e17f9efa94b)


Additional inputs are added by dragging an "item" block from the gray toolbox on the left into the "join" block.

## Text modification
The **to...append text** block adds the given text to the specified variable. In this case, it changes the value of the variable greeting from "hello" to "hello, there!"


![Image](https://github.com/user-attachments/assets/4b27aeb8-0cbe-439b-980a-e5f694020c13)


## Text length
The **length of** blocks count the number of letters, numbers, etc., in each text. The length of "We're #1!" is 9, and the length of the empty text is 0.


![Image](https://github.com/user-attachments/assets/d7e63ed0-d7de-4215-b2e9-47eb98da6b35)

![Image](https://github.com/user-attachments/assets/81ff5394-ae1f-4b93-8204-c40b70daa260)


## Checking for empty text
The **is empty** block checks whether the given text is empty (has length 0). The result is **true** in the first case and **false** in the second.


![Image](https://github.com/user-attachments/assets/af3f4f0f-314e-4666-a6ab-39432e7d7b55)

![Image](https://github.com/user-attachments/assets/a1ec13f7-464a-4149-be84-24216aaaf6cc)


## Finding text
These blocks can be used to check whether a piece of text is in another piece of text and, if so, where it appears. For example, this asks for the first occurrence of "e" in "hello". The result is 2.


![Image](https://github.com/user-attachments/assets/d20583f3-8383-4fdf-88fc-d643b43c309e)


This asks for the last occurrence of "e" in "hello", which, is also 2.


![Image](https://github.com/user-attachments/assets/ab96a8a5-888e-4708-b660-23fd05a9710f)


Whether **first** or **last** is selected, this block will give the result 0, since "hello" does not contain "z".


![Image](https://github.com/user-attachments/assets/45251ca9-1316-4d8c-aeac-7af2e74d56f4)


## Extracting text

### Extracting a single character
This gets "b", the second letter in "abcde":


![Image](https://github.com/user-attachments/assets/6f9decf3-0de8-4e0a-8af8-40e6d5ea4f67)


This gets "d", the second to last letter in "abcde":


![Image](https://github.com/user-attachments/assets/72ccacde-7925-4261-9f43-b6f51db8cdb9)


This gets "a", the first letter in "abcde":


![Image](https://github.com/user-attachments/assets/a9021795-cf29-4922-b7f9-2383b5ec56d5)


This gets "e", the last letter in "abcde":


![Image](https://github.com/user-attachments/assets/cc7859cf-4e98-439c-9cb5-929e34df382b)


This gets any of the 5 letters in "abcde" with equal probability:


![Image](https://github.com/user-attachments/assets/1b715738-1c48-4420-8cc9-e6be6c52df3a)


None of these modify the text on which the extraction is performed.

### Extracting a region of text
The **in text...get substring** block allows a region of text to be extracted, starting with either:
- letter #
- letter # from end
- the first letter

and ending with:

- letter #
- letter # from end
- the last letter

In the following example, "abc" is extracted.


![Image](https://github.com/user-attachments/assets/e7f857e7-ca1e-4cb1-8a65-475fdb7e066c)


## Adjusting text case
This block creates a version of the input text that is either:

- UPPER CASE (all letters upper-case)
- lower case
- Title Case (first letters upper-case, other letters lower-case)

The result of the following block is "HELLO".

Non-alphabetic characters are not affected. Note that this block on text in languages without case, such as Chinese.


![Image](https://github.com/user-attachments/assets/dcb500de-144e-47e2-abf8-872db6f40e2d)


## Trimming (removing) spaces
The following block removes space characters from:

- the beginning of the text
- the end of the text
- both sides of the text

The result of the following block is "hi   there". (Spaces in the middle of the text are not affected.)


![Image](https://github.com/user-attachments/assets/7100aa2d-1e05-4a6b-a596-755f8143b5aa)


## Counting the Number of Specific Substrings  
A function that counts and returns the number of times a specific word (substring) appears in a given string.   


![Image](https://github.com/user-attachments/assets/0dbb7d49-aa86-434b-8646-a32c4d2b4022)


`"abc, abc, ab"` contains `"abc"`, it returns `2`.  

## Replacing a Specific Character in a String  
A function that replaces a specific character in a string with another character. You can choose the character you want to replace and substitute it with a new one.  


![Image](https://github.com/user-attachments/assets/3db9eef5-ce9b-4a7f-888f-51ccf1080b37)


The string "abc, abc, ab" is modified by replacing "abc" with "ABC". The result of this block is "ABC, ABC, ab".

## Reversing a String  
A function that reverses the order of characters in a given string and returns a new reversed string.  


![Image](https://github.com/user-attachments/assets/0537da83-cab3-46b3-9aa9-93d9ac7a2fbd)


For example, reversing `"hello"` returns `"olleh"`. 

## Printing text
The **print** block causes the input value to be displayed in a pop-up window, as shown:


![Image](https://github.com/user-attachments/assets/b8702fed-f08d-4afa-b824-480884e2c682)

![Image](https://github.com/user-attachments/assets/2f0dec92-814f-4b71-8e16-62bc1984e68c)


## Getting input from the user
The following block creates a pop-up window that prompts the user to enter a name. The result is stored in the variable **name**:


![Image](https://github.com/user-attachments/assets/52b06b4f-f2af-4945-b631-7d592d98d089)


This is what the current version of the pop-up window looks like:


![Image](https://github.com/user-attachments/assets/d01999ad-f302-4643-a711-26c31eaeac44)


There is also a version of the block for getting a number from the user:


![Image](https://github.com/user-attachments/assets/9b036b08-c09d-4abd-af3a-f331e5adb0ad)