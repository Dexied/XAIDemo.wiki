**FOR UE5.5> you must use AsyncPhysicsTick instead EventTick!**

![line](https://github.com/Dexied/XAIDemo/assets/33525453/21d1ac7d-4880-4c9f-b962-4f47885725de)

To make the rotation of your AIs more synchronized on server and client - you can make predicted rotation on each side (server, client). To do this you will need to disable bSyncRotation in XAIMovementComponent settings:

![image](https://github.com/Dexied/XAIDemo/assets/33525453/72b121b7-c7cf-46ce-b0a5-31f891d284a9)

Also set bOrientRotationToMovement to true:

![image](https://github.com/Dexied/XAIDemo/assets/33525453/f625d34a-5847-4f26-863e-5b4c24161e6b)

Now let's add a Multicast event that will set XAIAITarget to all participants of the game (server and clients). Also inside this event we will disable bOrientRotationToMovement if we have a Target, since we will later locally calculate the AI rotation

![image](https://github.com/Dexied/XAIDemo/assets/33525453/af84173c-1705-4a0c-b432-47913f691ec5)

Now let's make, when our AI has noticed the target, then we will call the Multicast event we created:

![image](https://github.com/Dexied/XAIDemo/assets/33525453/87d9cf8a-49c5-4085-a6f3-19a41cfd4e6b)

And when our AI loses sight of the target, we will call Multicast event with an empty value to have our AI re-enable bOrientRotationToMovement

![image](https://github.com/Dexied/XAIDemo/assets/33525453/9106873d-223d-4e0c-8333-03a6b7b9915c)

Now let's enable us XAIVisionComponent on BeginPlay on the server side, since later on the client we will locally calculate the visible point. Usually XAIVisionComponent is only active on the server side, for better performance on the clients!

![image](https://github.com/Dexied/XAIDemo/assets/33525453/863acf14-3765-475c-ac4e-3c10c19e2df0)

![line](https://github.com/Dexied/XAIDemo/assets/33525453/21d1ac7d-4880-4c9f-b962-4f47885725de)

Now let's add this code on event tick in our XAIActor, below I will tell you more about how it works

![image](https://github.com/Dexied/XAIDemo/assets/33525453/1b788ac6-5bba-4cdf-a7a1-a122f5c09a46)


* When our AI sees the target, it will trigger a Multicast event that will disable bOrientRotationToMovement so that our AI doesn't turn to the direction of movement. We are disabling this parameter since we will now rotate the AI manually

![image](https://github.com/Dexied/XAIDemo/assets/33525453/828e8e37-effa-4541-82fe-1a4ad910d457)


* Now we will check if our TargetActor is valid, as we will rotate towards this TargetActor

![image](https://github.com/Dexied/XAIDemo/assets/33525453/5f2898dc-b9d0-427d-ab0d-0a870414aba9)

* Now let's call RotateTowardActorInterpolated to smoothly rotate our AI towards our TargetActor.

![image](https://github.com/Dexied/XAIDemo/assets/33525453/1485c8cb-4cbd-401e-97cb-8f3c9c57a5b3)

* You can use RotateTowardActor instead of RotateTowardActorInterpolated if you need instantaneous rotation

![image](https://github.com/Dexied/XAIDemo/assets/33525453/d5e93337-38d8-4d02-9734-2f2b749d9eca)

![line](https://github.com/Dexied/XAIDemo/assets/33525453/21d1ac7d-4880-4c9f-b962-4f47885725de)

Great, now you've set up a predicted AI rotation towards the target!

![line](https://github.com/Dexied/XAIDemo/assets/33525453/21d1ac7d-4880-4c9f-b962-4f47885725de)

ADDITIONAL EXAMPLE: If you want your AI to turn towards the point it sees, you can do this on Tick:

![image](https://github.com/Dexied/XAIDemo/assets/33525453/9073a541-1b00-43cc-a7e5-7247e2db82d2)

* As you'll notice, there's code like this added here. Since our XAIVision was enabled only on the server side, we will manually fill the Point value in the structure on the client. With GetVisionPointForActor we can get the first visible point, no matter if our XAIVision is on or off!

![image](https://github.com/Dexied/XAIDemo/assets/33525453/9fbbd64d-d0b5-4e3c-a815-674ebe4553da)

* Now just like before we will manually rotate our AI if bOrientRotationToMovement is off. This time we will turn towards the location (instead of Actor as we did before)

![image](https://github.com/Dexied/XAIDemo/assets/33525453/506fc3ee-cacc-497c-870b-fdcd2d8f5f05)

Great, now your AI will turn towards the point it sees!

