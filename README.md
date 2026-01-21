# Serverless Decoupled Microservice: Passphrase Discovery

## 📌 Project Overview
This project implements a **highly scalable, event-driven serverless architecture** designed to process thousands of files asynchronously under strict concurrency limits. Developed as a solution for the **IndiaSkills Cloud Computing Nationals (Day 2)**, it demonstrates the **Fan-Out** architecture pattern and **Queue-Based Load Leveling** on AWS.

The system was tasked with ingesting 5,000 encrypted files, performing cryptographic transformations, and validating results against a NoSQL database—all without provisioning a single server.

## 🏗 Architecture
**Pattern:** Event-Driven Fan-Out with Queue buffering.

`S3 (Ingest)` -> `SNS (Fan-Out)` -> `SQS (Buffer)` -> `Lambda (Compute)` -> `DynamoDB (State)`

1.  **Ingestion:** User uploads a ZIP of encrypted files to **Amazon S3**.
2.  **Trigger:** S3 Event Notifications publish messages to an **Amazon SNS** topic.
3.  **Buffering:** SNS pushes messages to an **Amazon SQS (FIFO)** queue. This decouples the ingestion rate from the processing rate, preventing throttling.
4.  **Processing:** **AWS Lambda** polls the queue (max concurrency: 50) and executes the decryption logic.
5.  **Persistence:** Results are atomically updated in **Amazon DynamoDB** tables (`Checks` for logs, `Matches` for successes).

## ⚙️ Tech Stack
* **Compute:** AWS Lambda (Python 3.9)
* **Integration:** Amazon SNS, Amazon SQS (FIFO)
* **Database:** Amazon DynamoDB (On-Demand Capacity)
* **Storage:** Amazon S3
* **IaC:** AWS CloudFormation / SAM

## 🔐 The "Decipher" Logic
The core Lambda function implements a specific decryption pipeline to recover the original passphrase:

1.  **String Extraction:** Parses raw text from S3 objects.
2.  **Transformation:**
    * Trims padding (First/Last 2 chars).
    * Reverses string direction.
    * Normalizes to lowercase.
3.  **Cryptographic Decryption:** Applies the **Atbash Cipher** substitution (Monoalphabetic cipher where A=Z, B=Y...).
4.  **Validation:** Queries the `Dictionary` DynamoDB table to verify the deciphered phrase.

## 🚀 Key Challenges & Solutions

### 1. Handling Throttling & Concurrency
* **Problem:** The requirement strictly limited Lambda concurrency to **50**, but thousands of files arrived simultaneously.
* **Solution:** Implemented **SQS** as a buffer. Instead of S3 triggering Lambda directly (which would hit concurrency limits instantly), S3 pushes to SQS. Lambda pulls messages only when capacity is available, ensuring 100% processing success without throttles.

### 2. Stateless Verification
* **Problem:** Security constraints forbade caching the password list locally in the function.
* **Solution:** Designed an optimized DynamoDB schema with the `Passphrase` as the Partition Key, allowing for O(1) lookups during the verification phase.

### 3. Data Integrity
* **Problem:** Tracking the status of 5,000 concurrent jobs.
* **Solution:** Used separate DynamoDB tables (`Checks` and `Matches`) to separate audit logs from successful discoveries, ensuring clear observability into the system's progress.

## 🛠️ How to Deploy
1.  **Prerequisites:** AWS CLI configured, Python 3.x installed.
2.  **Deploy Resources:**
    ```bash
    aws cloudformation deploy --template-file template.yaml --stack-name PassphraseDiscovery
    ```
3.  **Populate Dictionary:**
    Run the `seed_dictionary.py` script to upload the wordlist to DynamoDB.
4.  **Test:**
    Upload `frp-files.zip` to the input S3 bucket and monitor the CloudWatch logs.
