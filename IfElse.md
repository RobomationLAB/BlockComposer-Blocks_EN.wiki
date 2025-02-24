Conditional statements are central to computer programming. They make it possible to express statements like:

- If there is a path to the left, turn left.
- If score = 100, print "Well done!".
 
# Blocks

## If blocks
The simplest conditional statement is an **if** block, as shown:


![Image](https://github.com/user-attachments/assets/5ef36727-db36-452e-ab38-4b677f0f85cd)


When run, this will compare the value of the variable **x** to 100. If it is larger, "What a big number!" will be printed. Otherwise, nothing happens.

## If-Else blocks
It is also possible to specify that something should happen if the condition is not true, as shown in this example:


![Image](https://github.com/user-attachments/assets/fd0a5df2-3aa5-48da-aade-9f488b2709f6)


As with the previous block, "What a big number!" will be printed if **x** > 100; otherwise, "That's not very big." will be printed.

An **if** block may have zero or one **else** sections but not more than one.

## If-Else If blocks
It is also possible to test multiple conditions with a single **if** block by adding **else if** clauses:


![Image](https://github.com/user-attachments/assets/f1a63e37-d259-432c-93b5-2f7e3e4e33c2)


The block first checks if **x** > 100, printing "What a big number!" if it is. If it is not, it goes on to check if **x** = 42. If so, it prints "That's my lucky number." Otherwise, nothing happens.

An **if** block may have any number of **else if** sections. Conditions are evaluated top to bottom until one is satisfied, or until no more conditions are left.

## If – Else If – Else blocks
As shown here, **if** blocks may have both **else if** and **else** sections:


![Image](https://github.com/user-attachments/assets/1fa941ef-dc4b-42db-9321-0e108ea4189b)


The **else** section guarantees that some action is performed, even if none of the prior conditions are true.

An **else** section may occur after any number of **else if** sections, including zero.

# Block Modification
Only the plain **if** block appears in the toolbox:


![Image](https://github.com/user-attachments/assets/dab1169c-f895-41ac-974c-70b8f64bfe80)


To add **else if** and **else** clauses, the click on the gear icon, which opens a new window:


![Image](https://github.com/user-attachments/assets/1512da86-7b30-48f0-90bf-ccac5c44970d)


Drag **else if** and **else** clauses under the **if** block, as well as reordering and removing them. When finished, click on the gear icon, which closes the window, as shown here:


![Image](https://github.com/user-attachments/assets/659e029d-9ee4-469a-8525-1cf2b0f2dfd0)


Note that the shapes of the blocks allows any number of **else if** subblocks to be added but only up to one **else** block.