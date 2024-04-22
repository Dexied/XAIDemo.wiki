Create a new BlueprintClass inherited from "XAIActor":

![image](https://github.com/Dexied/XAIDemo/assets/33525453/4ad8a96f-3c8b-44a1-b74c-24696046c1ef)

Name it whatever you like, I'll call it "BP_XAIActor".

![image](https://github.com/Dexied/XAIDemo/assets/33525453/380aeb0e-5a03-4f73-a12a-8a9ebfe95041)

Open the created BP_XAIActor and select your SkeletalMesh:

![image](https://github.com/Dexied/XAIDemo/assets/33525453/5955c2c6-f3ed-4827-ad8a-d9f4a4d5a446)

![line](https://github.com/Dexied/XAIDemo/assets/33525453/e2ab5f89-abdb-4ada-a632-944c69866b3f)

Select XAIMovementComponent in the Components tab and then in the Details pane you will see your AI's movement settings, where you can adjust the speed and change motion data replication.

![image](https://github.com/Dexied/XAIDemo/assets/33525453/0c6025ad-9f81-499e-aa21-0270d2bba2ca)

![image](https://github.com/Dexied/XAIDemo/assets/33525453/cad2b8db-270f-49ee-a3c5-faac05fd66de)

![line](https://github.com/Dexied/XAIDemo/assets/33525453/e2ab5f89-abdb-4ada-a632-944c69866b3f)

* MaxWalkableAngle - has not yet been used
* MaxWalkSpeed - maximum AI movement speed
* WalkAccelerationSpeed - Specify how fast MaxWalkSpeed will increase.
* OrientRotationToMovement - If enabled, the AI will automatically rotate in the direction of the movement. Also if bSyncRotation is enabled then replicated rotation from the server will be used, if bSyncRotation is disabled then rotation will be predicted locally on remote clients!
* RotationAccelerationSpeed - Specify how fast the rotation will change if the bOrientRotationToMovement option is enabled
* SendMotionDataInterval - Specify the frequency of sending traffic data, e.g. a value of 0.05 means that 20 packets will be sent per second. 
* SyncLocation - Specify whether the location will be replicated (for single-player games this parameter can be disabled)
* CompressLocation - Specify whether player movement data will be compressed. If the option is enabled, this will reduce the size of the data sent, but will create additional computational overhead. You should also disable this option if you are creating an open-world game, as this option is limited to the maximum value!
* LocationIterpSpeed - This value is used to make the location change more smoothly.
* SyncRotation - If enabled, remote clients will see the replicated rotation from the server! When using bOrientRotationToMovement - we can turn this option off, as the rotation will be calculated locally on each client. Also, if you are creating a single-player game, you can turn this option off!
* CompressRotation - is used to compress data to reduce the load on the network!
* RotationInterpSpeed - Used for smoothness of turn changes.
* SyncLinearVelocity - If enabled, we will replicate linear velocity. Also, if you are creating a single-player game, you can turn this option off!
* CompressLinearVelocity - is used to compress data to reduce the load on the network!
* LinearVelocityInterpSpeed - Used to smoothly change the linear velocity between received motion frames!
* SyncAnglularVelocity, CompressAngularVelocity, AngularVelocityInterpSpeed - identical to LinearVelocity!

![line](https://github.com/Dexied/XAIDemo/assets/33525453/e2ab5f89-abdb-4ada-a632-944c69866b3f)

Click on ClassDefaults and in the Details pane you will see several XAIActor settings

![image](https://github.com/Dexied/XAIDemo/assets/33525453/a1486343-1bad-4066-a838-e8947137a32a)

![image](https://github.com/Dexied/XAIDemo/assets/33525453/b5016b77-1de3-43e2-bae8-7362c93e81c0)

* DefaultXAITaskObjectClass - just a variable to quickly access your main Task, which you can use in CreateXAITaskObject
* PathPointAcceptanceDistance - The distance at which your AI will count the intermediate point during MoveToLocation or MoveToActor
* DrawDebugPath - If enabled, you will see debug lines and points during MoveToLocation or MoveToActor
