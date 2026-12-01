AWS Auto Scaling Group (ASG):
=============================

* Today's goal: Understand how AWS automatically launches EC2 instances, maintains the required number of instances, handles traffic increases, and replaces unhealthy instances.

* We'll learn this from an AWS DevOps Engineer perspective, starting with fundamentals and moving to a real-world ALB + EC2 architecture.

First, understand the problem :
-------------------------------

* Imagine you have deployed an application on one EC2 instance.

<img width="799" height="513" alt="image" src="https://github.com/user-attachments/assets/ba10db91-ea45-4560-8286-622d559f0fe1" />

Your application is running on:

    EC2 Instance
    Instance Type: t3.medium
    Application: Empower
    Port: 8080


Now imagine:

    - At 9 AM, 100 users access your application.
    - At 11 AM, 5,000 users access your application.
    - At 2 PM, traffic drops to 200 users.

What problems can occur?

    1. One EC2 instance may not handle 5,000 users.
    2. CPU utilization may reach 95–100%.
    3. Application response time increases.
    4. Your application may become unavailable.
    5. When traffic decreases, you are still paying for an oversized EC2 instance.
We need a mechanism that automatically increases or decreases EC2 instances based on demand.

That is where Auto Scaling Group comes in.

What is an Auto Scaling Group?
------------------------------

* An AWS Auto Scaling Group is a service that automatically manages a group of EC2 instances.

It can:

    - Launch new EC2 instances.
    - Terminate unnecessary EC2 instances.
    - Replace unhealthy EC2 instances.
    - Maintain the desired number of EC2 instances.
    - Scale out when demand increases.
    - Scale in when demand decreases.

<img width="1036" height="506" alt="image" src="https://github.com/user-attachments/assets/7faadb2d-c695-4670-bf51-7b1239a90051" />

Think of ASG as an EC2 instance manager.

Three important ASG configurations:
-----------------------------------

* This is the most important foundation.

* Every Auto Scaling Group has three capacity settings.

 <img width="952" height="492" alt="image" src="https://github.com/user-attachments/assets/970481e8-48c2-4e30-8564-087cab5bf327" />

Understand each one:

    Minimum capacity = 2

ASG should maintain at least 2 instances under normal scaling operations.

    Desired capacity = 3

ASG tries to maintain 3 instances.

    Maximum capacity = 5

ASG cannot scale beyond 5 instances through its normal scaling policies.

How does Auto Scaling work?:
---------------------------

* Let's understand four scenarios.

# Scenario A: Initial deployment

      Min = 2
      Desired = 3
      Max = 5
      
      EC2-1  Running
      EC2-2  Running
      EC2-3  Running


Three instances are launched.

# Scenario B: Traffic increases

Suppose CPU utilization reaches 80%.

Your scaling policy says:
IF CPU utilization > 70%
THEN increase EC2 capacity


ASG increases the desired capacity.
Before: 3 EC2 instances

After:  4 EC2 instances


This is called Scale Out.


# Scenario C: Traffic decreases

Suppose CPU utilization drops to 20%.

Your scaling policy says:
IF CPU utilization < 30%
THEN decrease EC2 capacity


ASG reduces the desired capacity.
Before: 4 EC2 instances

After:  3 EC2 instances


This is called Scale In.

# Scenario D: EC2 instance becomes unhealthy

Suppose EC2-2 fails its health checks.
EC2-1 = Healthy
EC2-2 = Unhealthy
EC2-3 = Healthy


ASG detects the unhealthy instance and replaces it to maintain the required capacity.

This is called Instance Replacement.

<img width="890" height="692" alt="image" src="https://github.com/user-attachments/assets/1c6b27d1-9751-4138-a4ae-e90856feed35" />

<img width="952" height="406" alt="image" src="https://github.com/user-attachments/assets/33475d6c-34c7-4b2f-9453-dbe35baaff98" />


ASG + ALB integration — Real-world architecture:
------------------------------------------------

This is an important AWS DevOps production architecture.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/0ce9ef6b-da2f-42be-b9e3-06e8631cd144" />


Let's understand the traffic flow.

             
               Users
                  |
                  v
            Internet Gateway
                  |
                  v
            Application LB
                  |
            Target Group
                  |
         +--------+--------+
         |                 |
         v                 v
     EC2 Instance 1    EC2 Instance 2
         AZ-A              AZ-B
         |                 |
         +--------+--------+
                  |
           Auto Scaling Group



Consider this example:

    1. Users send requests to ALB.
    2. ALB forwards requests to healthy EC2 instances.
    3. Traffic increases.
    4. ASG launches additional EC2 instances.
    5. New instances register with the ALB Target Group.
    6. ALB starts routing requests to the new healthy instances.
Important distinction:

    - ALB distributes incoming application traffic.
    - ASG manages the number and health of EC2 instances.
    - Target Group connects the ALB to the EC2 instances.
They work together, but they perform different jobs.

<img width="693" height="336" alt="image" src="https://github.com/user-attachments/assets/f6fdb726-2fd5-42dc-8fd5-ef13cc33a154" />

<img width="982" height="527" alt="image" src="https://github.com/user-attachments/assets/85bf4651-a158-41b9-ac5d-bb740b4d8c2d" />

<img width="1003" height="706" alt="image" src="https://github.com/user-attachments/assets/0691cc16-54d4-4570-b086-43ac697390f4" />

<img width="1007" height="723" alt="image" src="https://github.com/user-attachments/assets/dc039fb7-cde7-434b-95ce-b3184e1ffa1a" />

<img width="883" height="163" alt="image" src="https://github.com/user-attachments/assets/16d71c3b-f35b-4686-98e9-ad815a142795" />

<img width="1016" height="642" alt="image" src="https://github.com/user-attachments/assets/dbf1a35e-db3b-4130-b131-d44f017f46c9" />

<img width="975" height="337" alt="image" src="https://github.com/user-attachments/assets/c0422c14-ccbd-4093-88ee-b7137223786d" />

<img width="986" height="621" alt="image" src="https://github.com/user-attachments/assets/4d910350-d63c-4f8c-8f4c-8ca5df265ef7" />

