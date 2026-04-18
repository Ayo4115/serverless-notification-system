# Serverless Notification Service

An event-driven AWS architecture designed to handle incoming API requests, process logic via Lambda, and dispatch notifications through SNS and SES/SMS, while maintaining a persistent record in DynamoDB.

## 🏗️ Architecture Overview

The workflow follows these steps:
1.  **API Gateway:** Receives incoming HTTPS requests.
2.  **AWS Lambda:** Processes the request payload and triggers the notification flow.
3. **Amazon SNS:** Acts as the message pub/sub bus to fan out notifications.
4. **Amazon SES/SMS:** Delivers the final email or text message to the user.
5. **Amazon DynamoDB:** Stores transaction logs and notification statuses for auditing.

   ## Architectural Diagram

   <img width="1400" height="933" alt="1_zoNTALeMQWNmjSOeMNeCAw" src="https://github.com/user-attachments/assets/32bd4c9f-651d-42de-a216-2a3bc7a4e84e" />

## 🚀 Step 1: Create the DynamoDB Table
Firs, we will use Amazon DynamoDB to store and track event details.
This table will store your event logs.
1. Go to the DynamoDB console.
2. Click Create table.
3. Table name: EventLogs
4. Partition key: EventID (String)
5. Sort key: Timestamp (Number or String)

<img width="1348" height="368" alt="image" src="https://github.com/user-attachments/assets/2a73332e-92e7-4ffa-aaa8-c61e095e2d28" />

## 🚀 Step 2: Create the SNS Topic and Subscribers
SNS will act as your "message hub."
1. Go to the SNS console and select Topics -> Create topic.
2. Select Standard type and name it NotificationTopic. Click Create topic.
3. Add Subscribers:
    . Click **Create subscription**.
   
    . **Protocol**: Select **Email** (or SMS).
   
      **Endpoint**: Enter your email address.

      Click **Create subscription** and then **confirm the subscription** in your email inbox.


## 🚀 Features
*   **Decoupled Logic:** SNS allows for easy scaling and adding more subscribers without changing the core Lambda logic.
*   **Fully Serverless:** No infrastructure to manage; scales automatically with demand.
*   **Auditing:** Every notification attempt is logged in DynamoDB for tracking.

## 🛠️ Tech Stack
*   **Compute:** AWS Lambda
*   **API:** Amazon API Gateway
*   **Messaging:** Amazon SNS (Simple Notification Service)
*   **Delivery:** Amazon SES (Simple Email Service) / SMS
*   **Database:** Amazon DynamoDB

## 📋 Prerequisites
*   AWS CLI configured with appropriate permissions.
*   Verified identities (Email/Phone) in SES/SNS.
*   Node.js/Python/Go environment (depending on your Lambda runtime).

## 🔧 Deployment
1. Clone the repository:
   ```bash
   git clone https://github.com
