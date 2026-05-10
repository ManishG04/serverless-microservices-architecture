# IndiaSkills Cloud Computing: National-Level Training Portfolio

This repository documents my implementation of the Official National 2022 Sample Test Projects for the IndiaSkills Cloud Computing competition. I use these modules to train for high-pressure, enterprise-grade cloud architecting under strict 4.5 to 6-hour time constraints per day.

## Day 1: Serverless API & NoSQL Modeling

**Goal:** Build a coffee shop application powered by serverless services on AWS.

### Architecture
<img width="1254" height="636" alt="image" src="https://github.com/user-attachments/assets/724ac6dd-a1b1-4f23-9e33-e958826f5d2b" />


### Technical Implementation

- **Stateless Web Interface:** Created a static website on S3 for beverage ordering.
- **Complex NoSQL Schema:** Managed data across three DynamoDB tables: Orders for timestamps, DIY for custom ingredient arrays, and Stocks for real-time inventory.
- **Lambda Pricing Logic:** Developed a function to calculate beverage costs by summing specific ingredient prices (e.g., Espresso at 2.25, Whiskey at 4.22) plus a 2.25 packaging overhead.
- **Persistent Audit Logs:** Automated the creation of "Order Notes" (.txt files) in S3 for every successful transaction.

## Day 2: Async Microservices & Passphrase Discovery

**Goal:** Recover an encrypted passphrase from 5,000 files using a decoupled, serverless architecture.

### Architecture
<img width="1414" height="733" alt="image" src="https://github.com/user-attachments/assets/b4727c03-a0ce-4ebf-8abe-8179eb05353b" />


### Technical Implementation

- **Event-Driven Fan-Out:** Used S3 Event Notifications to trigger an SNS Topic, which populated an SQS Queue.
- **Queue-Based Load Leveling:** To respect a 50-concurrency Lambda limit, I used SQS to buffer requests, allowing the system to process all 5,000 files without throttling.
- **Atbash Cipher Pipeline:** Built a Lambda engine to transform 14-character strings by trimming padding, reversing the text, and applying Atbash substitution ($A=Z, B=Y$).
- **Dictionary Validation:** Checked results against a read-only DynamoDB Dictionary table containing potential passphrases.

## Day 3: High-Availability Web Infrastructure

**Goal:** Architect a reliable, path-based routing solution for ecological data (flora and fauna).

### Architecture
<img width="1382" height="705" alt="image" src="https://github.com/user-attachments/assets/02967a52-dce4-4677-99b8-f9c1df37dbac" />


### Technical Implementation

- **Multi-AZ Fault Tolerance:** Designed an architecture across two Availability Zones using EC2 and an Application Load Balancer (ALB).
- **Path-Based Routing:** Configured the ALB to intelligently route traffic based on URL paths: /flora/* requests go to the Flora target group, and /fauna/* to the Fauna group.
- **Shared Storage via EFS:** Mounted an Amazon EFS volume to all EC2 instances to serve images, ensuring data consistency across the distributed fleet.
- **Data Automation:** Built a solution to automatically sync ecological image sets from S3 to the corresponding EFS directories.

## Competitive Achievements
- **National Medallion of Excellence:**  5th Place in National IndiaSkills Competition (Cloud Computing).
- **North Regional Gold Medalist:**  1st Place in North Regional IndiaSkills Competition (Cloud Computing).
- **State Gold Medalist:** 1st Place in Uttarakhand State IndiaSkills Competition (Cloud Computing).
- **AWS Jam Mastermind Elite:** Recognized for solving complex infrastructure challenges under pressure.
