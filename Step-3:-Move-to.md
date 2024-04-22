You can use MoveToLocation and MoveToActor to move the AI. They have delegates OnMoveUpdated and OnMoveFinished.

![image](https://github.com/Dexied/XAIDemo/assets/33525453/92a952d7-56a1-4647-9085-0e3b0106dfd7)

* OnMoveUpdated - triggers constantly (like EventTick) while AI is moving with MoveTo
* OnMoveFinished - Triggers when the AI has finished moving. Also returns XAIMoveResult (Success or Failed). 

To stop a MoveTo move, use the StopMoveTo function

![image](https://github.com/Dexied/XAIDemo/assets/33525453/868b43d4-ec46-4360-84c4-564d324b54e6)

![line](https://github.com/Dexied/XAIDemo/assets/33525453/804431be-ac9b-404e-94d5-8d6f57cd1b01)

Example of use:

![image](https://github.com/Dexied/XAIDemo/assets/33525453/9153e8f1-43ae-4cb5-9ba2-0d539f5bb8b1)
