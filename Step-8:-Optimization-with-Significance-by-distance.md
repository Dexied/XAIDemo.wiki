In 5.4 for XAIActor there is a system that will reduce the frame rate of the SkeletalMeshComponent depending on distance! 

**IMPORTANT: This system may not work if you are using SkeletalMeshComponentBudgeted from AnimationBudgetAllocator**

![line](https://github.com/user-attachments/assets/727aa78d-7a35-4c8c-9a5a-c0104ef81868)

To enable this system - go to ClassDefaults in your XAIActor

![image](https://github.com/user-attachments/assets/56a06516-bd3b-45b8-b297-1437126a785b)

![line](https://github.com/user-attachments/assets/727aa78d-7a35-4c8c-9a5a-c0104ef81868)

then find **Significance** in **Details** panel

![image](https://github.com/user-attachments/assets/4c674157-661e-4754-aa07-3a590f74281e)

![line](https://github.com/user-attachments/assets/727aa78d-7a35-4c8c-9a5a-c0104ef81868)

You need to create a Curve (float) and specify there the Tick interval for a certain distance!
I made two dots: **{Time: 1000, Value: 0}, {Time: 10000, Value: 0.5}**

![image](https://github.com/user-attachments/assets/64c955ab-7b63-4653-9ac2-a7a21af448bc)

![line](https://github.com/user-attachments/assets/727aa78d-7a35-4c8c-9a5a-c0104ef81868)

Save your Curve and set it to ClassDefaults-> SignificanceCurve!

![image](https://github.com/user-attachments/assets/f5752abb-b228-4a8f-a171-396a3456d48f)

![line](https://github.com/user-attachments/assets/727aa78d-7a35-4c8c-9a5a-c0104ef81868)

Now open ProjectSettings!

![image](https://github.com/user-attachments/assets/4def1033-0217-44d1-891e-fbe99d1a210c)

![line](https://github.com/user-attachments/assets/727aa78d-7a35-4c8c-9a5a-c0104ef81868)

find here **GameViewportClientClass** and select **XAIGameViewportClient**

![image](https://github.com/user-attachments/assets/c4d8da0e-4aa8-403d-b0ce-e6370a6038ad)

Then restart the project!

![line](https://github.com/user-attachments/assets/727aa78d-7a35-4c8c-9a5a-c0104ef81868)

Great, now your XAIs will decrease the Tick Interval in the SkeletalMeshComponent based on distance! This will improve performance!