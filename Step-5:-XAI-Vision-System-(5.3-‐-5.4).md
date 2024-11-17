![line](https://github.com/Dexied/XAIDemo/assets/33525453/dd8d31ad-a19c-42fb-91f5-7b08d2c79a95)

# The vision system was removed in version 5.5!
**Be sure to remove all XAIVisionComponent and XAIVisionInterface from all classes!**

***

**You can get the improved XVision plugin for free! To do this, write to us in Discord: [https://discord.gg/mqV52Qf](https://discord.gg/mqV52Qf)**

![line](https://github.com/Dexied/XAIDemo/assets/33525453/dd8d31ad-a19c-42fb-91f5-7b08d2c79a95)

You can use any vision system for XAIActor, but I've additionally created a very simple and optimized vision system that can make it easier for you to spot enemies.

If you want to use XAIVisionSystem, then open your XAIActor (in my case BP_XAIActor, which I created earlier) and add the XAIVisionComponent component: 

![image](https://github.com/Dexied/XAIDemo/assets/33525453/3b9c902e-a148-47ea-86c1-bff1146eb6d5)

![image](https://github.com/Dexied/XAIDemo/assets/33525453/c69344ff-e522-4509-9ad7-6b7f37c51591)

![line](https://github.com/Dexied/XAIDemo/assets/33525453/dd8d31ad-a19c-42fb-91f5-7b08d2c79a95)

Select a component in the Components section and then you will see the settings in the Details panel:

![image](https://github.com/Dexied/XAIDemo/assets/33525453/ba9120e2-3e5c-413e-9ac0-4a774c52f46b)

![image](https://github.com/Dexied/XAIDemo/assets/33525453/380ad825-5b70-4893-b0e1-24b53deed63b)

* DetectSphereRadius - The area in which XAIVision will detect targets
* LostSphereRadius - The area in which XAIVision will lose sight of the target
* bEnableAngle - If enabled, only targets that are inside the cone will be detected
* DetectAngle - The angle of the cone at which targets will be detected if bEnableAngle is enabled
* LostAngle - The angle of the cone at which targets will be lost from view if bEnableAngle is enabled
* DetectObjectTypes - ObjectTypes of objects to be detected
* BlockObjectTypes - ObjectTypes of objects that will not allow vision to pass through, e.g. so that vision doesn't work through walls!
Example: 
![image](https://github.com/Dexied/XAIDemo/assets/33525453/7f417dfa-2283-4f73-ab48-0c906f340dbf)
* bEnableDebug - If enabled, you will see XAIVision debug lines while playing the game!

![line](https://github.com/Dexied/XAIDemo/assets/33525453/dd8d31ad-a19c-42fb-91f5-7b08d2c79a95)

Also below you will see the delegates that are triggered when the target gets in range or is lost from them

![image](https://github.com/Dexied/XAIDemo/assets/33525453/9fed477a-9cb9-4a36-ae01-05d207c5152d)

![image](https://github.com/Dexied/XAIDemo/assets/33525453/a2b23052-3d76-4b3e-89d2-e0d673f0bdab)


* OnTargetDetected - fires when a target is detected. Returns the Actor and the first visible point! XAIVision cannot detect multiple enemies, so it will only return the result of the first object that comes into view. You must write it using the SetAIVisionTarget function or call SetActorIgnoredForDetect

![image](https://github.com/Dexied/XAIDemo/assets/33525453/aab8be6b-905e-4a4e-a62c-34652c5408e3)

Later you can clear the list of ignored Actors if you need to

![image](https://github.com/Dexied/XAIDemo/assets/33525453/23408c99-8931-4e77-8f4a-a0d47afaf4c2)


* OnTargetLost - triggers when the observed target is lost from sight!
* OnTargetUpdated - Called at the XAIVision tick rate when there is an AIVisionTarget set.

![line](https://github.com/Dexied/XAIDemo/assets/33525453/dd8d31ad-a19c-42fb-91f5-7b08d2c79a95)

By default, XAIVisionComponent is disabled and to enable or disable it, call Activate or Deactivate

![image](https://github.com/Dexied/XAIDemo/assets/33525453/0cdc5c33-5fb2-40fb-b65c-3e9e006bd29b)

![line](https://github.com/Dexied/XAIDemo/assets/33525453/dd8d31ad-a19c-42fb-91f5-7b08d2c79a95)

Refresh rate depends on Component Tick Interval 

![image](https://github.com/Dexied/XAIDemo/assets/33525453/b9b0d054-9955-475b-b1b4-ddc22e435ee2)

But you can change it, for example, if there is a target, we increase the frequency, if not, then we decrease it

![image](https://github.com/Dexied/XAIDemo/assets/33525453/ec69c5a5-dac7-45db-882f-781057fd3345)

![line](https://github.com/Dexied/XAIDemo/assets/33525453/dd8d31ad-a19c-42fb-91f5-7b08d2c79a95)

By default XVisionComponent will not see the target, since inside the target you must connect the XAIVisionInterface

For example, let's open our Player Character (in my case ThirdPerson Blueprint) and add an interface:

Click "Class Settings"

![image](https://github.com/Dexied/XAIDemo/assets/33525453/9f525f48-1dd4-4113-a32a-5bc4acbb9f31)

Click "Add" and select XAIVisionInterface

![image](https://github.com/Dexied/XAIDemo/assets/33525453/be59408b-b37e-4a97-b0c3-1a2342e62d56)

Now you will have the GetXAIVisionPoints function

![image](https://github.com/Dexied/XAIDemo/assets/33525453/b8540ddd-07a0-4b54-89ea-afb173e74b9e)

Open it and let's make three points that XAIVision Component will see. Place points in order of importance. Higher priority points at the very beginning!

![image](https://github.com/Dexied/XAIDemo/assets/33525453/f74746c5-a80d-4c12-9d00-0266fdc183b1)

![line](https://github.com/Dexied/XAIDemo/assets/33525453/dd8d31ad-a19c-42fb-91f5-7b08d2c79a95)

Great, now your AI will see your player
***

***
