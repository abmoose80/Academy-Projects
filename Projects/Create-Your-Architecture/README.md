Part 1: Traditional Server Scaling Design

Design Overview

Web application proposal:

Bohemia and Beyond

A company that specializes in private small group guided tours of castles in Central Europe.

The website would have the ability to make reservations for tours, give historical information of each location (when it was built, people and families that lived there) pictures, videos, tour itinerary, and be able to process payments.



![alt text](<Project CYA Traditional Server Scaling Design-1.png>)

Vertical and Horizontal Scaling

As this company would have a peak season (Spring – Autumn), the website would need to scale to meet the influx of web traffic.

Vertical Scaling

The way I would go about doing this is upgrading the Amazon RDS MySql database to adjust CPU, Memory and IOPS as more traffic flows to the website.

Business size	Amazon RDS instance types
Start up	db.t3.medium
Small	db.m6i.large

Medium	db.m6i.large

Large 	db.r6i.2xlarge


Resources allocation strategies:

- Increase vCPU
- Increase memory

Performance Considerations:

Benefits:
No redesigning for this architecture is required 
Easy to implement 
Would help the website with faster overall performance 


Drawbacks:

Can become expensive to maintain 
Database would be a single point of failure 
Hardware will reach maximum capacity at some point
Cost Considerations

Benefits:
Simpler infrastructure
Easier administration

Limitations:
High-performance RDS run up storage fee’s 
Costs increase significantly at larger instance sizes
Complexity Trade-Offs

Benefits
Easier deployment
Simpler maintenance
Fewer components to manage

Limitations:
Lower fault tolerance
Limited scalability


Horizontal Scaling

Setup, an auto scaling group for the EC2 instances would be the approach I would choose.


Metric	Threshold
CPU Utilization	Greater than 70%
Memory Usage	Greater than 75%
Average Response Time	Greater than 2 seconds
Request Count	Greater than 5,000 requests/minute

Scaling in Policy:


Metric	Threshold
CPU Utilization	Less than 30%
Memory Usage	Less than 40%
Request Count	Low for 15+ minutes


Performance Implications

Benefits:
Supports seasonal tourism spikes
Improved availability
Reduces response times
Provides fault tolerance

Limitations:
More network traffic between components
Requires distributed architecture planning


Cost Considerations

Benefits:
Pay for additional servers only when needed
Efficient utilization during off-peak periods

Limitations:
Additional costs for:
Load Balancers
Redis Cache
Monitoring Services


Complexity Trade-Offs

Benefits:
Excellent scalability
Improved resilience
Automatic recovery from failures

Limitations:
More complex application architecture
Increased monitoring requirements
Session management challenges


Part 2: Serverless Architecture Design
Serverless Components


![alt text](<Project CYA Serverless Architecture Design-1.png>)


Scaling and Management

One of, if not the biggest advantage of serverless architecture is its ability to auto scale. To me this is by far one of the major differences between Sever and Serverless networks. A key factor to handling the influx of user traffic and knowing when it is time to scale in with predefined metrics.

Automatic scaling behaviors
AWS -Lambda:

-Can scale out and scale down as demands increase or decreases, can support thousands of requests automatically.

CloudFront:
-Scales automatically and caches content at edge locations

API Gateway:
-Manages traffic, endpoint scaling, and request throttling

DynamoDB:
Adjusts in or out (up or down) without having been provisioned beforehand.

Resource Provisioning
Compared to traditional Server design where you must manage the OS, planning for growth or scaling down, and maintaining the Servers, AWS handles this automatically.

Monitoring and observability
Event Monitoring and CloudWatch are used here.

Event Monitoring would help with booking events, and notifications

CloudWatch helps with alerting, API metrics, logging, performance monitoring.

Both these services help make troubleshooting a lot smoother.


Differences Between Serverless and Traditional Scaling


Category	Traditional Architecture	Serverless Architecture
Scaling Model	Provisioned EC2 instances with Auto Scaling Groups	Automatic scaling by AWS services
Capacity Planning	Required	Minimal
Infrastructure Management	High	Low
Server Maintenance	Required	None
Deployment Complexity	Higher	Lower
Resource Utilization	May include idle resources	Pay only for usage

Cost models (on demand vs. provisioned)

Serverless (On-Demand)

You pay for:
Lambda invocations
Execution duration
API requests
DynamoDB read/write operations
CloudFront usage

Benefits:
Lower costs for unpredictable workloads
No charges for idle compute resources

Potential drawback:
Costs can increase quickly with prolong times of high traffic

Operational overhead

Serverless Architecture

AWS manages:
Infrastructure
Scaling
Availability
Platform updates

Traditional Architecture

Requires management of:

EC2 instances
Operating systems
Security patching 
Auto Scaling policies
Capacity planning

Scalability limits

Serverless Architecture

Benefits include:

Faster response to traffic spikes
Improved elasticity
Reduced risk of capacity shortages


Cold start considerations

A cold start occurs when AWS Lambda has been inactive and needs a moment to start up before handling a request. There might be slight delays with features that are not used often. For most end users, cold starts have little to no noticeable impact on the overall experience.


Part 3: Comparison and Analysis

Performance under varying load conditions, cost-efficiency at different scales of operation, cost predictability and response to traffic spikes.


Category	Traditional Architecture (EC2, ALB, RDS)	Serverless Architecture (Lambda, API Gateway, DynamoDB)
Performance Under Varying Load	Provides steady performance during normal operations but may require time to launch additional EC2 instances during demand increases.	Automatically scales to meet demand with minimal configuration, making it well suited for fluctuating workloads.
Cost Efficiency	More cost-effective for applications with steady, predictable traffic because resources run continuously.	More cost-effective for applications with unpredictable or low-to-moderate traffic because charges are based on actual usage.
Cost Predictability	Easier to predict costs since infrastructure is provisioned in advance.	Costs vary based on requests, execution time, and service consumption, making projections less predictable.
Response to Traffic Spikes	Auto Scaling can add servers automatically, but scaling may take several minutes.	Services such as Lambda and API Gateway automatically scale almost immediately to handle traffic spikes.
Consider the implications of each architecture on development workflows, deployment processes, maintenance requirements, monitoring and troubleshooting.

Area	Traditional Architecture	Serverless Architecture
Development Workflow	Developers must consider server configuration, deployment targets, and infrastructure management.	Developers focus primarily on application code and the needs of the business.
Deployment Process	Requires deployment of EC2 instances and management of server configurations.	Functions and services can be deployed independently, enabling faster releases.
Maintenance Requirements	Requires management of operating systems, patches, capacity planning, and server health.	AWS manages infrastructure, scaling, availability, and platform maintenance.
Monitoring and Troubleshooting	Monitoring must cover servers, operating systems, applications, and databases.	Monitoring focuses on service metrics, logs, and application behavior using CloudWatch and related services.


Traditional Architecture 

Traditional architecture is a good fit when traffic is steady, and the business wants more control over its servers and infrastructure. It also works well when costs need to be predictable and there is an IT team available to manage the environment.


Serverless Architecture 

A serverless architecture is a great option when traffic spikes, traffic dips throughout the year. It automatically adjusts to demand, requires less maintenance, and allows teams to focus on the application instead of managing servers.
