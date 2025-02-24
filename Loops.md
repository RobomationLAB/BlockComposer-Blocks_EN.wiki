There are two types of control blocks: [IfElse](IfElse) and these


# Blocks for Loop Creation

## Repeat
The simplest "repeat" block runs the code in its body the specified number of times. For example, the following block will print "Hello!" ten times.


![Image](https://github.com/user-attachments/assets/c44a4599-dc82-4c30-b11e-33bde69cce13)


### Repeat while
Imagine a game in which a player rolls a die and adds up all of the values rolled as long as the total is less than 30. The following blocks implement that game:

1. A variable named **total** gets an initial value of 0.
2. The loop begins with a check that **total** is less than 30. If so, the blocks in the body are run.
3. A random number in the range 1 to 6 is generated (simulating a die roll) and stored in a variable named **roll**.
4. The number rolled is printed.
5. The variable **total** gets increased by **roll**.
6. The end of the loop having been reached, control goes back to step 2.


![Image](https://github.com/user-attachments/assets/3e37baa2-341d-4bd6-ab02-96ab7f69fedc)


When the loop completes, any subsequent blocks (not shown) would be run. In our example, the loop would end after some number of random numbers in the range 1 to 6 had been printed, and the variable **total** would hold the sum of these numbers, which would be guaranteed to be at least 30.


### Repeat until
"Repeat while" loops repeat their bodies while some condition is true. "Repeat until" loops are similar except that they repeat their bodies until some condition is true. The following blocks are equivalent to the previous example because the loop contains until **total** is greater than or equal to 30.


![Image](https://github.com/user-attachments/assets/8a93a77b-b47f-4c60-a350-8fa728e6dd08)


## Count with
The **count with** block (called a **for loop** in most programming languages) advances a variable from the first value to the second value by the increment amount (third value), running the body once for each value. For example, the following program prints the numbers 1, 3, and 5.


![Image](https://github.com/user-attachments/assets/88133728-9c50-4ce4-a118-cdf2528bf149)


As shown by the two following loops, each of which prints the numbers 5, 3, and 1, the first input may be larger than the second. The behavior is the same whether the increment amount (third value) is positive or negative.


![Image](https://github.com/user-attachments/assets/5393bf91-08a9-4749-8af8-06ccede23c38)


## For each
The **for each** block is similar, except instead of giving the loop variable values in a numeric sequence, it uses the values from a list in turn. The following program prints each element of the list: "alpha", "beta", "gamma".


![Image](https://github.com/user-attachments/assets/3fce04cb-a180-414c-b901-1be67d045492)


# Loop Termination Blocks
Most loops run until the terminating condition (in the case of **repeat** blocks) is met or until all values have been taken by the loop variable (in the case of **count with** and **for each** loops). Two rarely needed but occasionally useful blocks provide additional means for controlling loop behavior. Although the below examples are for **for each** loops, they can be used with any type of loop.

## Continue with next iteration
The **continue with next iteration** (called **continue** in most programming languages) causes the remaining code in the body to be skipped and for the next iteration (pass) of the loop to begin.

The following program prints "alpha" on the first iteration of the loop. On the second iteration, the **continue with next iteration** block is run, skipping the printing of "beta". On the final iteration, "gamma" is printed.


![Image](https://github.com/user-attachments/assets/541983f0-30a7-4e5a-a192-a4fdc8bc8986)


## Break out of loop
The **break out of loop** block provides **an early exit from a loop**. The following program prints "alpha" on the first iteration and "breaks out" of the loop on the second iteration when the loop variable is equal to "beta". The third item in the list is never reached.


![Image](https://github.com/user-attachments/assets/ab67fd1f-d4c9-4a4f-b30b-014d9dff7d60)