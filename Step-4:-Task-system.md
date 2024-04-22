XAITask is an object that will help to separate the AI logic a bit, for example so that you don't have to write it every time in every AI.

XAITask is created using the CreateXAITaskObject function:

![image](https://github.com/Dexied/XAIDemo/assets/33525453/f0362f24-fff9-4154-904e-1030f51a0b1f)

The created XAITaskObject is automatically added to the XAITaskObjects array after creation:

![image](https://github.com/Dexied/XAIDemo/assets/33525453/adfd7c5e-6842-4b98-b00d-ffbb0e51bff7)


You can destroy XAITask using DestroyXAITaskObject or DestroyAllXAITaskObjects. **Remember to delete all XAITask before destroying your XAIActor**

![image](https://github.com/Dexied/XAIDemo/assets/33525453/63d41ba4-01f5-4842-9fc2-600dbf607edb)

You can also remove XAITask manually by calling DeactivateTask and then removing it from the XAITaskObjects array

![image](https://github.com/Dexied/XAIDemo/assets/33525453/1d21939a-3787-4a94-9f30-ff1e5d999bdd)


You can also just temporarily turn off the XAITaskObject and turn it back on when you need it using the ActivateTask and DeactivateTask functions

![image](https://github.com/Dexied/XAIDemo/assets/33525453/520c2dd7-8ca2-40b3-9d66-b49642b5d9ce)

