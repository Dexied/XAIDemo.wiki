To deactivate your XAI, you definitely need to call DestroyMassEntity, StopMoveTo, and StopFollowToActor! These functions are executed automatically when the XAI is destroyed, but you can call them prematurely!

![image](https://github.com/user-attachments/assets/cb501a9d-5eaa-42a9-a6dd-66e329f911c1)

You can also deactivate MovementComponent, XAIVisionComponent and XAITracerComponent, usually done in Multicast event if the game is networked!