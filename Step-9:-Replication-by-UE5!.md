XAI supports two motion replication options:

XAI Sync and Replicated Movement. You cannot use both systems at the same time, you have to choose! 

**IMPORTANT: IF YOU USING DEDICATED SERVER, USE UNREAL ENGINE REPLICATION (some problems detected for XAI Sync on dedicated server)**

![line](https://github.com/user-attachments/assets/0b9504f7-9a7f-45ec-8076-10686c8eff20)

**How to enable XAI Sync:**

1) Open your XAIActor and go to ClassDefaults

![image](https://github.com/user-attachments/assets/ddd75a05-dbe4-4190-a295-2c410556f619)


2) In Details panel find Replication grapth

![image](https://github.com/user-attachments/assets/b918b7df-e79b-42bd-a4fe-f63382e1e7df)

enable bReplicates and disable bReplicateMovement, set NetUpdateFrequency 20

3) Select XAIMovementComponent and go to details panel

![image](https://github.com/user-attachments/assets/c22ea870-ee28-4a93-b710-71edcba15aca)

4) Find Sync graph and set bEnableSync to true

![image](https://github.com/user-attachments/assets/4e4c0f78-395e-4efd-a726-f000efc49f4c)


![line](https://github.com/user-attachments/assets/0b9504f7-9a7f-45ec-8076-10686c8eff20)

**How to Enable Unreal Engine Replicated Movement:**

1) Select XAIMovementComponent and go to details panel

![image](https://github.com/user-attachments/assets/0ab60744-df9b-48d7-aa46-8f8ea757ea50)

2) Disable bEnableSync here

![image](https://github.com/user-attachments/assets/c249ffb7-048c-4268-abdb-e9dd27603112)

3) Go to Class Defaults

![image](https://github.com/user-attachments/assets/8be6c2a2-2fc6-4470-bbf9-4c6371f1c1f3)

4) In Details panel find Replication graph

![image](https://github.com/user-attachments/assets/36d0b0c3-24c7-4bcc-b0c2-886920c1559a)

As you see, you must enable bReplicateMovement, bReplicated, set NetUpdateFrequency 20, and set PhysicsReplicationMode to Default


![line](https://github.com/user-attachments/assets/0b9504f7-9a7f-45ec-8076-10686c8eff20)

Each system works well, test and see which system works best for you!