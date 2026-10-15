Welcome to the **XAI** wiki! (Documentation is up to date for version 5.8)

Here you can learn how to use the XAI plugin. On the right you can switch between the documentation steps!
If you need more help, message me on Discord: [Discord](https://discord.gg/mqV52Qf)


***
***

# Quick Start

> Here I'll tell you how to quickly set up your first AI

***

## Enabling asynchronous physics

> Open **``Project Settings``** and enable asynchronous physics and Physics Prediction.

> > <img width="578" height="386" alt="image" src="https://github.com/user-attachments/assets/93199d58-efbe-4ab8-a57f-dda063b8214d" />

> > <img width="755" height="490" alt="image" src="https://github.com/user-attachments/assets/e03aa671-af7c-49ab-a8a6-9517cfc2bbec" />

> > <img width="640" height="88" alt="image" src="https://github.com/user-attachments/assets/c78b2ca1-e6a4-4508-b987-4a696579444e" />

***

## Create a new **``Blueprint``** based on **``XAIActor``**

> <img width="396" height="630" alt="image" src="https://github.com/user-attachments/assets/5e7cb699-8bc1-49f2-aa71-9f40ad67f3f3" />

> <img width="618" height="618" alt="image" src="https://github.com/user-attachments/assets/01d50852-015c-4371-9ffc-4971511896b4" />

> <img width="105" height="174" alt="image" src="https://github.com/user-attachments/assets/81a3bcef-8bed-423d-b029-0ce776e9439f" />

***

## Set up your XAIActor Blueprint

> <img width="109" height="175" alt="image" src="https://github.com/user-attachments/assets/652e1be6-7245-4890-a8a0-3f7b35899ad1" />

***

> Assign your **SkeletalMesh** and **AnimInstance**, and set the correct **transform** for the **SkeletalMeshComponent**

> <img width="358" height="370" alt="image" src="https://github.com/user-attachments/assets/638bb244-b9a0-489b-a628-6fe8f6382d80" />

> <img width="544" height="508" alt="image" src="https://github.com/user-attachments/assets/58d17668-649a-4dff-a4a5-373f7fcf9604" />

***

> Set **``FloorObjectTypes``** to match those of the surface your AI will walk on

> > <img width="359" height="274" alt="image" src="https://github.com/user-attachments/assets/b3cbd73d-c978-4dd5-bb94-039c2fa322d6" />

> > <img width="383" height="348" alt="image" src="https://github.com/user-attachments/assets/4f512a08-5d3c-44dd-bc79-0f557233aec5" />

***

> Configure the collision in **``RootCapsuleComponent``**

> > <img width="356" height="283" alt="image" src="https://github.com/user-attachments/assets/4502fefb-fac6-43b2-a98f-b3aaa820a581" />

> > <img width="610" height="670" alt="image" src="https://github.com/user-attachments/assets/36a8361b-034f-42be-af10-129b3618649b" />

***

> Enable replication in **``Class Defaults``**

> > <img width="798" height="132" alt="image" src="https://github.com/user-attachments/assets/2bfb922a-3463-4642-8149-fd96a8a4dec0" />

> > <img width="532" height="448" alt="image" src="https://github.com/user-attachments/assets/24c3e421-5d7d-4e69-bdc7-ad5de2edf2c8" />

***

> Enablde **``DrawDebugPath``** in **``Class Defaults``**

> > <img width="795" height="146" alt="image" src="https://github.com/user-attachments/assets/d252a9b1-7949-4eab-9784-fa29d9adc212" />

> > <img width="473" height="133" alt="image" src="https://github.com/user-attachments/assets/9e061e2c-d58b-4072-b9d5-3bdb5c386c82" />

***

## Move to a random location

> Go to the **``Event Graph``** and add movement logic on **``BeginPlay``**

> > <img width="107" height="174" alt="image" src="https://github.com/user-attachments/assets/ffa1e9bf-49f8-4bbe-bd57-fa7f9a6a3421" />

> > <img width="880" height="691" alt="image" src="https://github.com/user-attachments/assets/f3ed767f-af55-4bac-8dd6-c9b17e1045cc" />

> > <img width="1324" height="1001" alt="image" src="https://github.com/user-attachments/assets/e52a91b2-5056-4ca1-85e2-e5580fad0318" />

***

## Set the ``GameViewportClient`` in ``Project Settings`` to ``XAIGameViewportClient``

> <img width="924" height="570" alt="image" src="https://github.com/user-attachments/assets/37f44383-afdb-4a93-9e6d-7ff5a4bb2d77" />

***

## Add your XAIActor Blueprint with navigation to the level and test it

> <img width="910" height="829" alt="image" src="https://github.com/user-attachments/assets/fdfbe67e-2a46-4fd4-b4b2-574f9aab399c" />

> <img width="1028" height="833" alt="image" src="https://github.com/user-attachments/assets/e4cdf10d-8280-42c8-a6f7-1a2096793549" />
