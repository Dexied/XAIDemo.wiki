To deactivate your XAI, you definitely need to call StopActiveMovement and DestroyMassEntity! These functions are executed automatically when the XAI is destroyed, but you can call them prematurely!

![image](https://github.com/user-attachments/assets/157ace49-9811-4736-9727-aa9e2ad6d65e)


You can also deactivate MovementComponent, usually done in Multicast event if the game is networked!