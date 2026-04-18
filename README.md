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

<img width="1368" height="334" alt="image" src="https://github.com/user-attachments/assets/403da93b-facc-4b8e-9226-52fb8b00554d" />

## Subscription

Once created, **copy the ARN** — you’ll need it in your Lambda configuration.


<img width="1351" height="548" alt="image" src="https://github.com/user-attachments/assets/687d6928-3481-4c1e-96d5-0f771801a77c" />


## Step 3: Create the Lambda Function

The Lambda function will process the API request, publish to SNS, and log to DynamoDB.

1. Go to the Lambda console -> Create function.
2. Name it NotificationHandler and select Python 3.x as the runtime.
3. Permissions: Under "Change default execution role," ensure it has permissions to write to CloudWatch Logs, DynamoDB, and SNS.


<img width="1378" height="421" alt="image" src="https://github.com/user-attachments/assets/70eabd75-8e70-404f-a383-8558a046fa7f" />


IAM Role -  Permission

<img width="1365" height="589" alt="image" src="https://github.com/user-attachments/assets/0b7ac600-c4b7-49fc-8071-6b8ce46f797d" />

## Set Environmental Variables:

In the Lambda Console, go to Configuration > Environment variables.

   . Add SNS_TOPIC_ARN: (Paste your ARN here)
     
   . Add TABLE_NAME: EventLogs


<img width="1338" height="525" alt="image" src="https://github.com/user-attachments/assets/e0215b05-3a52-4d2e-8032-5ddd8e31871e" />



## Python code



```bash
import boto3
import json
import uuid
import os
from datetime import datetime

# Initialize AWS clients
sns = boto3.client('sns')
dynamodb = boto3.resource('dynamodb')

# Retrieve values from Environment Variables
# Set these in the Lambda 'Configuration' tab under 'Environment variables'
TOPIC_ARN = os.environ.get('SNS_TOPIC_ARN')
TABLE_NAME = os.environ.get('TABLE_NAME', 'EventLogs')

def lambda_handler(event, context):
    table = dynamodb.Table(TABLE_NAME)
    
    try:
        # 1. Parse Event Data from API Gateway
        # Handles cases where body might be a string or already a dict
        body = event.get('body', '{}')
        if isinstance(body, str):
            body = json.loads(body)
            
        event_name = body.get('event_name', 'Default Event')
        event_type = body.get('event_type', 'General')
        recipients = body.get('recipients', 'Subscribers')
        message = body.get('message', 'No message content')
        
        event_id = str(uuid.uuid4())
        timestamp = datetime.utcnow().isoformat()

        # 2. Publish to SNS
        sns_response = sns.publish(
            TopicArn=TOPIC_ARN,
            Message=message,
            Subject=f"Notification: {event_name}"
        )

        # 3. Log to DynamoDB
        table.put_item(
            Item={
                'EventID': event_id,
                'Timestamp': timestamp,
                'EventName': event_name,
                'EventType': event_type,
                'Recipients': recipients,
                'DeliveryStatus': 'SentToSNS',
                'SNS_MessageID': sns_response.get('MessageId')
            }
        )

        return {
            'statusCode': 200,
            'headers': {'Content-Type': 'application/json'},
            'body': json.dumps({
                'status': 'Success',
                'event_id': event_id,
                'message': 'Notification sent and logged.'
            })
        }

    except Exception as e:
        print(f"Error processing notification: {str(e)}")
        return {
            'statusCode': 500,
            'body': json.dumps({'error': 'Internal Server Error', 'details': str(e)})
        }
```


## Step 4: Setup API Gateway (The Trigger)

This creates the URL endpoint to trigger the system.

1. Go to **API Gateway -> Create API -> HTTP API**.
2. Click Add Integration and select Lambda. Choose your NotificationHandler function.
3. **API** name: NotificationAPI.
4. Configure routes: Method: POST, Resource Path: /notify.
5. Click Create. You will receive an Invoke URL.


<img width="1376" height="359" alt="image" src="https://github.com/user-attachments/assets/d058554e-05c5-499e-b7e0-c97aa093dcfe" />

## Invoke URL


<img width="1380" height="552" alt="image" src="https://github.com/user-attachments/assets/6fc366a5-0d60-475c-b59a-a6b466247e2a" />


## Step 5: Testing the System

You can trigger the event test directly inside AWS:

1. Go to your Lambda function in the AWS Console.
2. Click the Test tab.
3. For Event JSON, paste the BELOW sample payload

```bash
{
    "body": "{\"event_name\": \"User Signup\", \"event_type\": \"Auth\", \"recipients\": \"admin@example.com\", \"message\": \"A new user has just signed up for your service!\"}"
}
```

## Test- 2

```bash
{
    "event_name": "Database Alert",
    "event_type": "Critical",
    "recipients": "dev-team@example.com",
    "message": "High CPU usage detected on your main database cluster!"
}
```

## Test- 3


```bash
{
    "event_name": "Discount Code",
    "event_type": "Marketing",
    "recipients": "all-users@example.com",
    "message": "Get 20% off your next order with code SAVE20!"
}
```

## Test-1 - Result

<img width="1364" height="555" alt="image" src="https://github.com/user-attachments/assets/c04a3313-549b-46fb-9225-356f1860682f" />

## Testt-2 - Result


<img width="1362" height="558" alt="image" src="https://github.com/user-attachments/assets/cf1ef031-fcab-408a-94b0-cc28eac75a7e" />


## Test-3 - Result


<img width="1365" height="544" alt="image" src="https://github.com/user-attachments/assets/e11fd943-20c2-4465-a192-29678b02321f" />


## Notification Emails


<img width="1299" height="574" alt="image" src="https://github.com/user-attachments/assets/90504829-dd39-4bc0-bc4b-fcdcf57b9b76" />


## The Final Verification: DynamoDB

1. Navigate to the DynamoDB Console.
2. Select Tables from the left menu and click on EventLogs.
3. Click the Explore table items button in the top right.
4. You should see an item with the event_id

Check for these specific columns in the row:
. EventName: User Signup
. DeliveryStatus: SentToSNS
. Timestamp: (The UTC time of your test)

<img width="1351" height="545" alt="image" src="https://github.com/user-attachments/assets/5af6b469-8d4f-4638-b6e1-3b63ffcc90af" />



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


##  🚀 Conclusion

***This project demonstrates how powerful AWS’s serverless ecosystem can be. With just a few managed services — Lambda, SNS, API Gateway, SES, and DynamoDB — you can build a scalable, cost-effective, event-driven architecture with minimal operational overhead.***

