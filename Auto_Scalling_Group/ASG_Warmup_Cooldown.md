Instance warmup
-------------------
* Imagine your application runs on an EC2 Auto Scaling Group behind an Application Load Balancer.

* When CPU utilization increases, ASG launches a new EC2 instance.

But the new instance needs time to:

    - Boot the operating system.
    - Start the application.
    - Load dependencies.
    - Become healthy in the ALB target group.
    - Start handling production traffic.
During this period, the instance is warming up.

Example:

    - Instance launched at 10:00 AM.
    - Instance warmup configured to 300 seconds.
    - Warmup period ends at 10:05 AM.

* This means AWS Auto Scaling ignores a newly launched EC2 instance's high resource usage during its first five minutes of booting up so it doesn't accidentally launch even more instances.



Cooldown period:
----------------

* Cooldown is a waiting period after a scaling activity, mainly associated with Simple Scaling policies.

* Its purpose is to prevent ASG from repeatedly launching or terminating instances before it can evaluate the effect of the previous scaling action.

* This describes the Auto Scaling cooldown period, which forces the Auto Scaling Group (ASG) to pause and wait after launching or terminating an instance before it is allowed to make another scaling change.

* Example:

Suppose:

    - Desired capacity: 2 EC2 instances.
    - CPU utilization increases above 80%.
    - ASG launches 1 additional instance.
    - Default cooldown: 300 seconds (5 minutes).
During the cooldown, Simple Scaling waits before initiating another scaling activity.


Why? The newly added capacity may reduce CPU utilization. ASG needs time to observe that effect instead of immediately launching more instances.


<img width="1251" height="367" alt="image" src="https://github.com/user-attachments/assets/ea948d3d-1584-45aa-9652-ba61fe09a3e1" />
