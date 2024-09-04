1. Enable the **"Animation Budget Allocator"** plugin

![image](https://github.com/Dexied/XAIDemo/assets/33525453/10c9efed-8e67-48c3-af20-3e4d12dcc4be)

2. Open your XAIActor and click on SkeletalMeshComponent

![image](https://github.com/Dexied/XAIDemo/assets/33525453/c7b3e5bb-c787-4e40-ab11-edd3323c4a95)
 
3. In the Details panel, change ComponentClass to SkeletalMeshComponentBudgeted

![image](https://github.com/Dexied/XAIDemo/assets/33525453/573fc918-030f-4389-865b-eb145def1f07)

4. Then enable in this component "Auto Calculate Significance"

![image](https://github.com/Dexied/XAIDemo/assets/33525453/8d52ff09-4e40-4bb0-9379-1665b3f745f8)

5. Then open your Player Character (in my case BP_ThirdPersonCharacter) and call on begin play **"Enable Animation Budget"**

![image](https://github.com/Dexied/XAIDemo/assets/33525453/120ca865-1301-4f0b-9e03-62d5b0195c3d)


![line](https://github.com/Dexied/XAIDemo/assets/33525453/60ad443f-33a9-4822-8b5a-a9a729cd3db9)

That's all. Now your AIs are at their best!

For more information see here:
[Anim Budget Allocator Epic Wiki](https://dev.epicgames.com/documentation/de-de/unreal-engine/animation-budget-allocator-in-unreal-engine%3Fapplication_version%3D5.3%3Fapplication_version%3D5.3%3Fapplication_version%3D5.3%3Fapplication_version%3D5.3?application_version=5.3)