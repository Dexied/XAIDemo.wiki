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

***

3) Optimize Render settings in ProjectSettings! You can significantly increase your FPS by setting the following render settings:

Go to ProjectSettings -> Rendering

<img width="581" height="372" alt="image" src="https://github.com/user-attachments/assets/b763acea-161e-474f-b2a5-8766ec45f173" />

<img width="348" height="1297" alt="image" src="https://github.com/user-attachments/assets/5aebf78b-3a88-4d88-b573-59a0ec36fcb5" />


<img width="1059" height="1012" alt="image" src="https://github.com/user-attachments/assets/69e0cee0-e5d7-45f0-9406-9ccae1fbdd9e" />

<img width="1056" height="1134" alt="image" src="https://github.com/user-attachments/assets/09f554c5-1892-4aed-aa7f-65244ef2f760" />

<img width="1057" height="791" alt="image" src="https://github.com/user-attachments/assets/c5709a6b-0905-4bfc-853d-54e70a8940f6" />

<img width="1055" height="708" alt="image" src="https://github.com/user-attachments/assets/e615753f-ff3e-4619-8edf-7f73e797d2cf" />

<img width="1055" height="1001" alt="image" src="https://github.com/user-attachments/assets/2ff2f250-947d-4ff0-b189-4036cdb01175" />

<img width="1057" height="949" alt="image" src="https://github.com/user-attachments/assets/4c9259fb-309f-4201-8a4e-d2fe619ac5d3" />

<img width="1053" height="219" alt="image" src="https://github.com/user-attachments/assets/38d16bfd-d998-4879-bd6b-abe40560c881" />


***

Go to ProjectSettings -> Windows

If you switch to directX11, your performance will increase, also switch to sm5, which will also increase performance

<img width="337" height="631" alt="image" src="https://github.com/user-attachments/assets/10f584eb-675e-479e-8f9f-1a277df62423" />

<img width="1077" height="604" alt="image" src="https://github.com/user-attachments/assets/815fa7a7-27b9-457b-9ccd-a05156541f69" />



***

3) Building a project using ProjectLauncher (legacy). Building a project using ProjectLauncher's Shipping version can also improve performance in build:

Add a new build profile to ProjectLauncher:

<img width="570" height="149" alt="image" src="https://github.com/user-attachments/assets/a30d4995-892d-4a6e-86f3-9e362a717f19" />

<img width="1007" height="610" alt="image" src="https://github.com/user-attachments/assets/52f9dd6b-be08-4cf0-a4ec-b99cb96ac0be" />


<img width="1328" height="378" alt="image" src="https://github.com/user-attachments/assets/6b45add0-8fc5-4413-945f-927bb2eb782a" />

<img width="1331" height="579" alt="image" src="https://github.com/user-attachments/assets/f8fc378e-37d3-41a9-b841-dbeb2510a5bf" />

<img width="1330" height="834" alt="image" src="https://github.com/user-attachments/assets/a88f4b13-06ef-4534-8af3-fddafa8e45a4" />

<img width="1329" height="455" alt="image" src="https://github.com/user-attachments/assets/9ca02fcb-3888-4768-9f5c-7e3cf6387d33" />

***

4) Optimization of materials! Enable **FullyRough** (for all materials where possible) and disable **ApplyFogging** (for transparent materials only). These options will significantly simplify your materials.

<img width="508" height="1324" alt="image" src="https://github.com/user-attachments/assets/9d340900-40c0-43e5-a0f3-d382f840c24f" />

<img width="508" height="33" alt="image" src="https://github.com/user-attachments/assets/aa7099fa-a518-4ce2-a29d-3f3140e5cce2" />

<img width="508" height="44" alt="image" src="https://github.com/user-attachments/assets/ce2fc6cb-ffd0-401d-854a-1680fd7d2fc8" />
