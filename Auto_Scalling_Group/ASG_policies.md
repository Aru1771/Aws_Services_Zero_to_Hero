Types of Auto Scaling policies:
--------------------------------

<img width="983" height="375" alt="image" src="https://github.com/user-attachments/assets/68104978-3d34-40c0-a90a-127fbd16a778" />

Target Tracking Scaling Policy:
-------------------------------

Definition: Target Tracking automatically increases or decreases the number of EC2 instances to maintain a selected CloudWatch metric around a target value.


Step Scaling Policy:
----------------------

Definition: Step Scaling increases or decreases the number of EC2 instances based on how far a CloudWatch metric breaches a configured alarm threshold.

Unlike Target Tracking, you define the scaling adjustments for different levels of metric breach.

<img width="691" height="397" alt="image" src="https://github.com/user-attachments/assets/0fed7d4d-829c-456b-8591-f6ddfad04c8d" />


Simple Scaling Policy:
----------------------

Definition: Simple Scaling performs one predefined scaling adjustment when a CloudWatch alarm enters the ALARM state. 
It uses a cooldown period between scaling activities.


<img width="475" height="261" alt="image" src="https://github.com/user-attachments/assets/a3614363-ac75-4052-8b93-41da1f4c9348" />

<img width="956" height="340" alt="image" src="https://github.com/user-attachments/assets/0c9cdc70-9694-4fe8-a5a5-ac71f4f74a2b" />

<img width="1041" height="577" alt="image" src="https://github.com/user-attachments/assets/8bb22a70-bd66-4458-b6e2-0f0372700ad6" />

<img width="1007" height="445" alt="image" src="https://github.com/user-attachments/assets/5a9c29d6-0818-42bc-81fe-33b33ee45746" />

<img width="1012" height="697" alt="image" src="https://github.com/user-attachments/assets/77be3e12-c384-4b04-afd7-58145a058e2e" />
