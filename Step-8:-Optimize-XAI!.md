1) Turn off the unnecessary Tick! You can disable ticks in XAIActor, XAIMovementComponent, RootCapsuleComponent, SkeletalMeshComponent!

![image](https://github.com/user-attachments/assets/8a2a4925-763d-4656-a5df-fe38209a69fd)


The XAIMovementComponent only uses ticks for RootMotion with asynchronous physics disabled. If you use asynchronous physics, you can disable ticks in this component.

***

2) SkeletalMesh optimization: simplifying AnimBP, creating LODs for SkeletalMesh, simplifying materials, and reducing the texture resolution used in materials! Also, test with and without nanites in SkeletalMesh.

SkeletalMeshComponent optimized settings: 

<img width="389" height="280" alt="image" src="https://github.com/user-attachments/assets/593179e1-666b-4312-b6eb-31788c59b76e" />

<img width="641" height="733" alt="image" src="https://github.com/user-attachments/assets/c76d09b3-28c5-4743-b675-4804d8f07411" />

<img width="639" height="385" alt="image" src="https://github.com/user-attachments/assets/c0007cd8-815d-43cb-85a7-4bb4dd02cc36" />

<img width="640" height="1035" alt="image" src="https://github.com/user-attachments/assets/54e664b1-5614-49b9-9362-0567b41a72bc" />

<img width="642" height="469" alt="image" src="https://github.com/user-attachments/assets/6162ee49-440c-47b8-b6d4-e28e7da70a89" />

<img width="646" height="709" alt="image" src="https://github.com/user-attachments/assets/94cc3659-63ff-4641-80c9-926cef416c56" />



