In block coding, **control blocks** manage the flow of a program.  
They perform functions such as stopping execution when certain conditions are met, waiting for a specified duration, or detecting input events.  

# Blocks

## Wait  
The **Wait** block pauses execution for a **specified duration** before executing the next command.  
This block is useful for executing actions at regular intervals or introducing delays between actions.  


![Image](https://github.com/user-attachments/assets/8523cf14-435d-4e0b-8adb-46c199f24a93) 


## Wait one frame    
The **wait one frame** block pauses execution for **one frame** (approximately **0.001 seconds**) before executing the next command.  
It is useful when controlling execution at the frame level.  


![Image](https://github.com/user-attachments/assets/97bf3c84-c609-4635-a5fc-9012983f4292)


## Key Down / Key Up    
- **Key down**: Triggers an action **when a key is pressed**.  
- **Key up**: Triggers an action **when a key is released**.  


![Image](https://github.com/user-attachments/assets/352e8800-fc53-4edd-8a31-55b5b51ba1c0)


The following block prints `"stop"` when the spacebar is pressed.  


![Image](https://github.com/user-attachments/assets/a72cd0cc-b86b-4718-9e4b-71b83611ae89)


## Keypressed
The **keypressed** block detects **multiple key presses simultaneously** and triggers an action.  
It supports up to **five** keys, including modifier keys like `Shift`, `Ctrl`, and `Alt`.  


![Image](https://github.com/user-attachments/assets/ecf10546-3dd6-4d3c-8a3d-ff5348b20772)


The following block prints `"Keypress event"` when `Shift + Space` is pressed.  


![Image](https://github.com/user-attachments/assets/f141063a-8fa2-4ac7-afa0-1513a2f462a2)


## Log  
The **Log** block prints specific variables or property values in real-time **to the console**, allowing program behavior analysis.  
It is useful for **debugging**, checking values, or tracking data changes.  


![Image](https://github.com/user-attachments/assets/b6322200-fedd-4a73-85d2-b463dc3d6865)


The following example prints a random integer in the console.  


![Image](https://github.com/user-attachments/assets/979994aa-1c5d-432e-a2ec-a7f05f16799c) 


## Scope  
The **Scope** block visualizes changes in specific values in **real-time graphs** in the **Scope window** for easier data analysis.  
Graph color, minimum/maximum values, and range can be configured. It is useful for **visualizing sensor data** and tracking variable changes.  


![Image](https://github.com/user-attachments/assets/845ef7e0-578f-4111-becd-925fa0bbea36)


The following example displays random variable values as a red graph.  


![Image](https://github.com/user-attachments/assets/3381fcc8-e661-40c8-9079-e8c04e0e53d5)


## Comment  
The **Comment** block allows adding **explanations** to the code without affecting execution.  
Using comments improves **code readability** and makes maintenance easier.  


![Image](https://github.com/user-attachments/assets/a6f70340-d499-434b-9704-9a3a95277dc7)

![Image](https://github.com/user-attachments/assets/2c36c017-1417-4b88-aa04-7ff3563e85d1)


## Exit  
The **Exit** block immediately **stops program execution** and refreshes the page, resetting it to its initial state.  
It is useful for implementing forced exit conditions.  


![Image](https://github.com/user-attachments/assets/0d0c654f-3fc5-4163-a8be-c1a0bc9d60b7)
