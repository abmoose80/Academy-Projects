Part 1: Traditional Server Scaling Design

1. Design Overview

Propose a web application idea (e.g., e-commerce platform, social media site) and outline its core functionalities.

Bohemia and Beyond

A company that specializes in private small group guided tours of castles in Central Europe.

The website would have the ability to make reservations for tours, give historical information of each location (when it was built, people and families that lived there) pictures, videos, and be able to process payments.

Core Functionalities 

This website would provide the following:

-Photos and virtual tours
-Signup and login page for users
-Booking and payment features
-Search box for tours and locations that are offered including the price
-Trip/Itinerary planning
-Admin dashboard 



-Create a high-level architecture diagram incorporating load balancers, web servers, application servers, and databases.


![alt text](<Traditional Server Scaling Design-1.png>)

2. Vertical and Horizontal Scaling
Explain how you would implement vertical scaling for your database layer.

As the company grows and more traffic comes t the website the primary Database would need to be upgraded to handle the influx of demand. This could be done by increasing the number of CPU’s, storage size, expanding the size of memory or selecting a large database size, ie, going from dbt3.medium to dbm6i.xlarge.


Design a horizontal scaling strategy using an Auto Scaling Group for the web and application server layers. Include a load balancer in your architecture to distribute incoming traffic.


![alt text](<Vertical and Horizontal Scaling-1.png>)


The above diagram shows Application Load Balancers (ALBs) and Ec2 auto scaling groups (ASGs) to show how traffic would be distributed

Discuss the benefits and limitations of each scaling strategy in the context of your application.

Horizontal scaling adds more servers rather than increasing the size of existing servers.

Benefits
-High Availability If one EC2 instance fails, traffic is automatically routed to healthy instances.
-Fault Tolerance deployed across multiple AZ’s to reduce the risk of outages.

- Elastic Scalability the system can automatically scale from a few hundred users to thousands of users without manual intervention.
-Improved Performance workloads are distributed evenly across multiple servers, reducing bottlenecks.
- Cost Efficiency additional resources are only spun up when needed

Limitations
Increased Complexity

Requires configuration of auto scaling groups (ASG’s) , Load Balancers, health checks, and monitoring
Communication between multiple servers can introduce additional latency.




PART 2. Serverless Architecture Design

1. Serverless Components
Redesign the architecture of the same web application using AWS Lambda functions for backend processing.
Incorporate other serverless services (e.g., Amazon DynamoDB, API Gateway) to support your application's functionalities.
Include a diagram showing how these serverless components interact with each other and how they're exposed to the front end.


![alt text](<Serverless Architecture Design-1.png>)

2. Scaling and Management

Discuss how serverless architecture simplifies scaling and management aspects of the application.


Highlight the differences in scaling behavior between serverless and traditional server-based scaling, emphasizing aspects like cost, operational overhead, and scalability limits.





Traditional vs. Serverless 


| Feature | Traditional Architecture | Serverless Architecture |
| :--- | :--- | :--- |
| **Web Tier** | EC2 Web Servers | S3 + CloudFront |
| **Application Tier** | EC2 Application Servers | AWS Lambda |
| **Traffic Distribution** | Elastic Load Balancer | API Gateway |
| **Database** | Amazon RDS | DynamoDB |
| **Scaling Method** | Auto Scaling Groups | Automatic Service Scaling |
| **Infrastructure Management** | Moderate to High | Minimal |
| **Cost During Low Usage** | Pay for running servers | Pay only when used |
| **Fault Tolerance** | Requires configuration | Built into AWS services |
| **Maintenance Effort** | Higher | Lower |



Benefits:

-High availability
-Auto scaling
-Only paying for services used
-Quick deployment

Drawbacks:

-Time for Lambda functions to run (15 minutes max)
-Latency for Lambda functions that don’t run very often
-Troubleshooting across multiple services
-Not being able to control the infrastructure

Serverless designs are the most appealing to me as they will scale out and scale in during periods of high and low traffic. Traditional designs also have an appeal as operating them provides cost savings because it’s a pay as you go price structure.

Part 3: Comparison and Analysis

The Bohemia and Beyond webpage was designed using two different platform types.
1. A traditional design using Amazon EC2, RDS, Application load balancers, and 2. A Serverless design using API Gateway, DynamoDB, S3 buckets, Lambda, and CloudFront.


Performance Under Varying Load Conditions

| Factor | Traditional Architecture | Serverless Architecture |
| :--- | :--- | :--- |
| **Low Traffic** | Servers remain running even when utilization is low, resulting in unused capacity. | Resources are consumed only when requests occur, making them highly efficient during idle periods. |
| **Moderate Traffic** | Auto Scaling Groups automatically add EC2 instances as demand grows, helping maintain consistent performance. | Automatically scales with incoming requests without requiring infrastructure changes. |
| **High Traffic** | Performance depends on scaling and database capacity, with additional EC2 instances added as needed. | AWS services automatically scale with demand, handling traffic spikes without manual intervention. |
| **Traffic Spikes** | Scaling may require several minutes for new EC2 instances to launch and become healthy. | Scales almost immediately to demand, though Lambda cold starts may introduce slight latency for infrequently used functions. |
| **Database Performance** | Amazon RDS supports complex database workloads and can be scaled up as demand increases. | DynamoDB automatically scales to handle growing traffic but is less suited for complex relational data. |



Cost Efficiency at Scale

| Cost Factor | Traditional Architecture | Serverless Architecture |
| :--- | :--- | :--- |
| **Compute Costs** | Continuous charges for EC2 instances regardless of utilization. | Pay-per-execution pricing for Lambda functions. |
| **Infrastructure Costs** | Costs include servers, load balancers, storage, monitoring, and database services. | Costs are driven primarily by requests, execution time, storage, and data transfer. |
| **Low Utilization Workloads** | Higher costs because servers remain active. | Very cost-effective because services are only billed when used. |
| **Steady Predictable Workloads** | Often becomes more economical at extremely large scale due to reserved capacity options. | Can become more expensive with continuously high traffic. |
| **Scaling Costs** | Additional EC2 instances increase operating costs. | Costs increase linearly with usage and require little operational effort. |



Development, Deployment, and Maintenance Implications



| Area | Traditional Architecture | Serverless Architecture |
| :--- | :--- | :--- |
| **Development** | Familiar architecture with broad framework support. | Requires event-driven application design. |
| **Deployment** | Multiple applications and web servers must be updated and maintained. | Individual Lambda functions can be deployed independently. |
| **Infrastructure Management** | Requires regular updates, maintenance, and capacity planning. | AWS manages operating systems, scaling, and infrastructure. |
| **Monitoring** | Centralized around servers and applications. | Monitoring spans multiple managed services and can be more distributed. |
| **Maintenance Effort** | High due to server administration requirements. | Low because most infrastructure management is handled by AWS. |


The traditional approach offers more control, while serverless reduces maintenance and simplifies deployment.


Use Cases
When Traditional Architecture Is Preferred

A traditional EC2-based design is often the better choice for:
•	Complex applications that need long-running processes, custom networking, or full server control (e.g., ERP systems, financial platforms, and real-time applications).
•	Consistently high traffic workloads where reserved infrastructure can be more cost-effective than pay-per-use services.
•	Strict security or compliance requirements that require direct control over servers and operating systems, such as government or healthcare applications.


When Serverless Architecture Is Preferred
A serverless architecture is often the better choice for:
•	Unpredictable traffic where automatic scaling can handle demand changes without extra planning.
•	Fast-moving projects where teams want to focus on building features instead of managing infrastructure.
•	Event-driven applications such as booking systems, mobile apps, and notification services.
•	Small IT teams that want to reduce maintenance and operational overhead.


Deliverables
Architecture Diagrams
Traditional Scalable Architecture


![alt text](<Traditional Server Scaling Design-2.png>)


This design uses load balancers, auto-scaling web and application servers, and an Amazon RDS database with a main database, backup database, and read replica to improve availability and handle growth.

Horizontal Scaling Design

![alt text](<Vertical and Horizontal Scaling-2.png>)


This design uses auto-scaling servers, load balancers, and a multi-AZ deployment to provide high availability and automatically adjust capacity as traffic changes.


Serverless Architecture


![alt text](<Serverless Architecture Design-2.png>)


This architecture uses AWS services such as CloudFront, S3, API Gateway, Lambda, Cognito, and DynamoDB to provide automatic scaling, lower maintenance, and high availability without managing servers.

Summary:

Traditional Architecture
Components
•	EC2 Web Servers
•	EC2 Application Servers
•	Application Load Balancers
•	Amazon RDS
•	Auto Scaling Groups
•	Multi-AZ deployment strategy
Scaling Strategy
•	Horizontal scaling through Web and Application Auto Scaling Groups
•	Vertical scaling through RDS instance upgrades
•	Read replicas to reduce reporting workload on the primary database
Design Rationale
This design provides more control and predictable performance, making it a good fit for complex applications and long-running workloads.

Serverless Architecture
Components
•	Amazon S3
•	Amazon CloudFront
•	API Gateway
•	AWS Lambda
•	DynamoDB
•	Cognito
Scaling Strategy
•	Automatic scaling with Lambda and DynamoDB
•	Global content delivery through CloudFront
•	Managed user authentication with Cognito
Design Rationale
This design automatically scales, reduces maintenance, and is a good fit for applications with changing traffic patterns.

