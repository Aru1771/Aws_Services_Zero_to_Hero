AWS Application Load Balancer – Health Checks
----------------------------------------------

* The most important concept: An ALB health check determines whether a registered target (EC2 instance, IP address, or container) is healthy enough to receive traffic.

<img width="988" height="522" alt="image" src="https://github.com/user-attachments/assets/e4a91623-c653-47b8-8ff3-fc738541346c" />

<img width="1015" height="570" alt="image" src="https://github.com/user-attachments/assets/e2976ad9-9e8c-4718-930b-24ca370cf950" />

<img width="742" height="477" alt="image" src="https://github.com/user-attachments/assets/d9a61f66-c725-405b-9986-37f7bbc1bfcf" />

* Health check path: This is the endpoint ALB calls to verify application health.

* Interval: How frequently ALB sends health-check requests.

* Timeout: Maximum time ALB waits for a response.

* Healthy threshold: How many consecutive successful checks are needed to change an unhealthy target to healthy.

* Unhealthy threshold: How many consecutive failed checks are needed to change a healthy target to unhealthy.

* Success codes (Matcher): Which HTTP response codes ALB accepts as successful.

<img width="862" height="441" alt="image" src="https://github.com/user-attachments/assets/25945f58-c7d6-4361-a435-174fe535a2a8" />

<img width="650" height="407" alt="image" src="https://github.com/user-attachments/assets/49a74973-9c1c-4a49-a315-d52dd211ad57" />
