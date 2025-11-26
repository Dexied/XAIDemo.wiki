Create a new BlueprintClass inherited from "XAIActor":

![image](https://github.com/Dexied/XAIDemo/assets/33525453/4ad8a96f-3c8b-44a1-b74c-24696046c1ef)

Name it whatever you like, I'll call it "BP_XAIActor".

![image](https://github.com/Dexied/XAIDemo/assets/33525453/380aeb0e-5a03-4f73-a12a-8a9ebfe95041)

Open the created BP_XAIActor and select your SkeletalMesh:

![image](https://github.com/Dexied/XAIDemo/assets/33525453/5955c2c6-f3ed-4827-ad8a-d9f4a4d5a446)

![line](https://github.com/Dexied/XAIDemo/assets/33525453/e2ab5f89-abdb-4ada-a632-944c69866b3f)

Select XAIMovementComponent in the Components tab and then in the Details pane you will see your AI's movement settings:

![image](https://github.com/Dexied/XAIDemo/assets/33525453/0c6025ad-9f81-499e-aa21-0270d2bba2ca)

![image](https://github.com/user-attachments/assets/b0682a1a-6536-48d5-bfd9-3bf909ee4cda)

***

Click on ClassDefaults and in the Details pane you will see several XAIActor settings

![image](https://github.com/Dexied/XAIDemo/assets/33525453/a1486343-1bad-4066-a838-e8947137a32a)

![image](https://github.com/user-attachments/assets/187962f2-0980-404d-8a13-c88b0024656a)

***

Custom AnimInstance. Create an AnimBlueprint inheriting from XAIAnimInstance. You can use a regular AnimInstance or an XAIAnimInstance. The difference is that XAIAnimInstance already calculates some data in C++, which can improve performance with large numbers of AIs.

<img width="430" height="864" alt="image" src="https://github.com/user-attachments/assets/57357b8e-0573-4c12-b406-fe9f5f909e27" />


<img width="425" height="654" alt="image" src="https://github.com/user-attachments/assets/87a486eb-3a93-4b23-ba7a-883b51e9946f" />

Here is a list of available data that you can use:

<img width="343" height="373" alt="image" src="https://github.com/user-attachments/assets/a53046db-ebf6-4460-a1db-815635fdb526" />

