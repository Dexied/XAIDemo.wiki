This component is used for collision detection, for example during an attack with a melee weapon.

![image](https://github.com/Dexied/XAIDemo/assets/33525453/90f0e6ee-14b6-4875-b46d-0b956335b456)

To use it - add XAITracerComponent to your XAIActor or any other Character/Pawn. This component, like XAIVisionComponent, work with all classes and can be used in all Actors

![image](https://github.com/Dexied/XAIDemo/assets/33525453/fba77cdf-b9b2-4c1c-a9b5-108756da9f65)

For example, add a SceneComponent and place it on the edge of your sword

![image](https://github.com/Dexied/XAIDemo/assets/33525453/8e37470b-453d-482b-9dfd-3e6030f48b63)

Then select your XAITracerComponent again and set the name of your SceneComponent in settings

![image](https://github.com/Dexied/XAIDemo/assets/33525453/b2657179-a28a-4d37-ba29-a842188ec032)

![image](https://github.com/Dexied/XAIDemo/assets/33525453/08f0a885-4abf-44c4-a96a-af42bd47a601)

![line](https://github.com/Dexied/XAIDemo/assets/33525453/0452c41f-fb21-48f3-9c09-428c0914901b)

How to use?

For example, during animation - we will activate and deactivate this component in order to detect objects that it hits

![image](https://github.com/Dexied/XAIDemo/assets/33525453/6b28b210-c8f5-44db-9913-2f4b7506fd01)

We will receive the result of the hit in the OnXAITracerHit event

![image](https://github.com/Dexied/XAIDemo/assets/33525453/e4860803-ab2c-4f03-9ba1-cf6b598a073f)

![line](https://github.com/Dexied/XAIDemo/assets/33525453/0452c41f-fb21-48f3-9c09-428c0914901b)

The animation montage will look like this:

![image](https://github.com/Dexied/XAIDemo/assets/33525453/253ef9ed-09e6-483e-b77f-52d71204c703)

