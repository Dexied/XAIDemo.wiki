**How to Enable Unreal Engine Replicated Movement:**

1) Go to Class Defaults

![image](https://github.com/user-attachments/assets/8be6c2a2-2fc6-4470-bbf9-4c6371f1c1f3)

2) In Details panel find Replication graph

![image](https://github.com/user-attachments/assets/36d0b0c3-24c7-4bcc-b0c2-886920c1559a)

As you see, you must enable bReplicateMovement, bReplicated, set NetUpdateFrequency 20, and set PhysicsReplicationMode to ***Default*** or  ***PredictiveInterpolation(WIP)*** (PredictiveInterpolation work only in 5.5>)! I recommend using PredictiveInterpolation(WIP) for 5.5!

3) Open ProjectSettings and open Physics page and enable ***EnablePhysicsPrediction*** option!

![image](https://github.com/user-attachments/assets/443d2670-f558-4b4a-abee-cf54923f0b33)

![image](https://github.com/user-attachments/assets/bef9bdd6-0221-47a7-9a55-305154f780cc)

![line](https://github.com/user-attachments/assets/0b9504f7-9a7f-45ec-8076-10686c8eff20)

Each system works well, test and see which system works best for you!


![line](https://github.com/user-attachments/assets/0b9504f7-9a7f-45ec-8076-10686c8eff20)

for UE5.3< only: you must disable bEnableSync in XAIMovementComponent to use bReplicateMovement or if you want use bEnableSync, you must disable bReplicateMovement!

![line](https://github.com/user-attachments/assets/0b9504f7-9a7f-45ec-8076-10686c8eff20)

Also you can use MotionReplicator plugin to make your AI replication smoother! [Motion Replicator on FAB!](https://www.fab.com/listings/81b55abe-26e4-4c82-a710-edf16d48ce84)
