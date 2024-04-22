XAITask is an object that will help to separate the AI logic a bit, for example so that you don't have to write it every time in every AI.

XAITask is created using the CreateXAITaskObject function **(Be sure to write the created XAITaskObject to a variable so that the garbage collector does not destroy the object)**:

![image](https://github.com/Dexied/XAIDemo/assets/33525453/c45b4066-f444-4fef-aee8-cf883f2f28c7)

To delete an XAITaskObject - just call DeactivateTask and then clear the variable it was written to!

![image](https://github.com/Dexied/XAIDemo/assets/33525453/64800cac-31bf-4625-a6f2-a9ca24229b8d)



You can also just temporarily turn off the XAITaskObject and turn it back on when you need it using the ActivateTask and DeactivateTask functions

![image](https://github.com/Dexied/XAIDemo/assets/33525453/520c2dd7-8ca2-40b3-9d66-b49642b5d9ce)

![line](https://github.com/Dexied/XAIDemo/assets/33525453/bb9fea0b-2af6-4197-8d05-245bec6d89cd)

Let's create an XAITaskObject - to do this, create a new blueprint from the XAITaskObject class

![image](https://github.com/Dexied/XAIDemo/assets/33525453/1158c015-784b-49f1-8adc-b9f106cd913d)

You can name it whatever you want, I'll call it **BP_RandomMoveXAITaskObject**

![image](https://github.com/Dexied/XAIDemo/assets/33525453/4c9838aa-6963-4092-a458-58a1cafbf76f)



