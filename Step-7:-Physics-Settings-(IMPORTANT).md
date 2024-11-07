# **Support for asynchronous physics has been added in version 5.4 and above!**

![line](https://github.com/user-attachments/assets/c5265124-7afe-4119-87d9-5c9fd3b3d6c7)

**Let's take a look at the XAI settings with asynchronous physics turned off!**

1) Open Project Settings and disable TickPhysicsAsync option:

![image](https://github.com/user-attachments/assets/5876b278-f5de-46bf-8d4a-41b8d0205ca7)


2) Open XAIActor blueprint and select RootCapsuleComponent, we have to lock the three axes of rotation! XYZ

![image](https://github.com/user-attachments/assets/6519344c-e7d9-4eef-9fd0-ee401a34b34d)

![image](https://github.com/user-attachments/assets/4e58620d-ba6b-46f9-8f8a-79ca1a68f54a)

3) If you call AI rotation functions in a GameThread, such as EventTick or your other Events, you must uncheck **bUsePhysicsThreadAPI**!

![image](https://github.com/user-attachments/assets/63b46702-af39-409a-9f4c-90f37cdbaebd)



![line](https://github.com/user-attachments/assets/c5265124-7afe-4119-87d9-5c9fd3b3d6c7)

![line](https://github.com/user-attachments/assets/c5265124-7afe-4119-87d9-5c9fd3b3d6c7)

**Now let's look at XAI with asynchronous physics enabled!**


1) Open Project Settings, find the physics settings here and enable TickPhysicsAsync! :

![image](https://github.com/user-attachments/assets/92f09ed5-7328-497d-97ad-dd1ff180a8e3)


2) Open XAIActor, select RootCapsuleComponent and unlock the Z axis of rotation!

![image](https://github.com/user-attachments/assets/f7042093-78b7-412d-b76f-571c19085c25)

![image](https://github.com/user-attachments/assets/e66daf90-c6aa-4581-8dd3-fc18185dba25)


3) You must call functions to control the physics inside the AsyncPhysicsTick! Also, here's a list of additional functions you can use!

![image](https://github.com/user-attachments/assets/662ad2fc-06ca-4776-96e0-fcd67015ca7b)
