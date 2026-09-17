1. You can use MoveTo function to move the AI. 

<img width="1388" height="589" alt="image" src="https://github.com/user-attachments/assets/817ec724-ff60-4dcd-b84a-679920097cc1" />

***

2. To stop a MoveTo, use the StopMoveTo function

![image](https://github.com/Dexied/XAIDemo/assets/33525453/868b43d4-ec46-4360-84c4-564d324b54e6)

***

3. FollowToActor - used to make the XAI follow the TargetActor! Aborted will be called if the distance between XAI and TargetActor is greater than AbortDistance

![image](https://github.com/user-attachments/assets/2486f882-6aca-43a8-a7c1-852d1ceb674b)

*** 

4. To stop, use StopFollowToActor

![image](https://github.com/user-attachments/assets/10723cf1-d539-4bab-9edb-6f830075db60)

***

MoveTo will automatically stop if you call FollowToActor and vice versa!

***

You can also pause for active movement! For example you want to temporarily pause MoveTo or FollowToActor for 1 second, use PauseActiveMovement and UnpauseActiveMovement functions for this purpose!

![image](https://github.com/user-attachments/assets/979f4003-34e5-4e45-9c59-ba63ff1da059)

To stop MoveTo and FollowToActor completely use StopActiveMovement, this will automatically call StopMoveTo and StopFollowToActor!