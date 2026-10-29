# Functions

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

***
***

# Filters 5.7 and <

Three filters are currently available: XAINavigationQueryFilter, XAIArcNavigationQueryFilter, XAIZigZagNavigationQueryFilter.

* **``XAINavigationQueryFilter``** — an empty filter, but you can add XAINavigationQueryFilterInterface to your XAIActor and override some functions to create custom paths during MoveTo.

* **``XAIArcNavigationQueryFilter``** — used to create curved paths along an arc.

* **``XAIZigZagNavigationQueryFilter``** — used to create curved paths in a zigzag pattern.

***
***

To use the filters, create a new Blueprint from the desired filter and configure it, then use this filter in the MoveTo function.

* <img width="424" height="664" alt="image" src="https://github.com/user-attachments/assets/25bc0bee-2625-403a-b55b-9d3babb3ba0a" />

* <img width="616" height="572" alt="image" src="https://github.com/user-attachments/assets/54235ccf-f78b-4d69-a519-5d49c52562a5" />

***

* <img width="106" height="173" alt="image" src="https://github.com/user-attachments/assets/10bd120f-a79e-4fb3-a4b3-9f877f9a0254" />

* <img width="844" height="596" alt="image" src="https://github.com/user-attachments/assets/125eccf9-f667-4224-9924-d9a5e2cebc91" />

*** 

* <img width="1060" height="563" alt="image" src="https://github.com/user-attachments/assets/9a23b97c-1c7b-4896-95dc-59202f4e3064" />

Now your AI will create a unique path


# Filters 5.8 and >

> Inside your XAIActor, call MoveTo and select one of the filters (XAINavigationQueryFilter, XAIArcNavigationQueryFilter, XAIZigZagNavigationQueryFilter).
> > <img width="479" height="702" alt="image" src="https://github.com/user-attachments/assets/cccb6dc2-fece-4a6d-b9d7-833acffe293d" />

> Now the XAINavigationQueryFilterInterface is already built into your XAIActor; you need to override one of the functions (GetXAIArcNavigationQueryFilterSettings or GetXAIZigZagNavigationQueryFilterSettings)

> > <img width="385" height="226" alt="image" src="https://github.com/user-attachments/assets/c0c49be2-6ce6-427c-a4e3-9aed4678302e" />

> > <img width="1008" height="478" alt="image" src="https://github.com/user-attachments/assets/43410fab-7fda-40f7-badd-7f4c5cfefef7" />

> That's it! This is done for convenience and so that your parameters can be more dynamic!