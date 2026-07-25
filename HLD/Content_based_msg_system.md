# **Content Based messaging system**

Content-Based Messaging (or Content-Based Routing) is a messaging pattern where the message content determines where the message should go.

Instead of sending every message to every consumer, the system examines the message and routes it based on its fields.

Example

Suppose an e-commerce application publishes order events.

Messages:

{
  "orderId": 101,
  "amount": 1500,
  "country": "India"
}
{
  "orderId": 102,
  "amount": 25000,
  "country": "USA"
}

The message broker (or router) checks the content.

                     Order Events
                           │
                           ▼
                  Content-Based Router
                  (Examines Message)
                  /              |              \
                 /               |               \
      India Queue         USA Queue      High Value Queue
Example Rules

If:

country = India

→ Send to India Queue

If:

country = USA

→ Send to USA Queue

If:

amount > 10000

→ Send to High Value Order Queue

The routing decision is based on the content, not who sent the message.

Real Example

Imagine your payment service publishes:

{
  "paymentType": "CreditCard",
  "amount": 5000
}

Router:

Payment Event
      │
      ▼
Content Router
      │
 ┌────┴─────┐
 ▼          ▼
Credit      UPI
Service     Service

Or:

paymentType = CreditCard

↓

Credit Card Processor

Difference from Pub/Sub
Pub/Sub
Publisher

↓

Topic

↓

Service A

Service B

Service C

Every subscriber receives the message (unless filtered by subscription).

Content-Based Routing
Publisher

↓

Router

↓

Message Content

↓

Specific Queue/Consumer

Only the matching consumer receives the message.

Where is it used?
Order processing
Payment routing
Fraud detection
Logistics
Banking
Insurance claim processing
Azure Example

Suppose your application uses Azure Service Bus.

Order message:

{
  "country": "India",
  "priority": "High"
}

A routing component (or Service Bus rules on subscriptions) can direct it:

Order Event

↓

Topic

↓

Subscription Rule

↓

High Priority Orders

Another message:

{
  "country": "USA"
}

can be routed to a different subscription.

Interview Answer ⭐

If asked:

"What is content-based messaging?"

You can answer:

"Content-based messaging is a messaging pattern in which the content of a message is inspected and used to determine its destination. Instead of broadcasting every message to every consumer, a router or broker evaluates fields such as order type, country, or priority and forwards the message only to the appropriate queue or consumer. This improves scalability and ensures each service processes only the messages relevant to it."

Easy way to remember

Without content-based routing:

Order Created

↓

Every Service receives it

With content-based routing:

Order Created

↓

Check message content

↓

Route only to the relevant service

This pattern is especially useful in event-driven microservices, where different services are interested in different kinds of events or messages.

## Implementation
1. Azure Service Bus (Most relevant for you)

Suppose your application publishes:

{
  "country": "India",
  "priority": "High"
}

Create a Topic:

OrderTopic

Subscriptions:

OrderTopic

├── IndiaSubscription
│      Filter:
│      country = 'India'
│
├── USSubscription
│      Filter:
│      country = 'USA'
│
└── HighPrioritySubscription
       Filter:
       priority = 'High'

The broker automatically routes messages based on the filters.

2. RabbitMQ

RabbitMQ has different exchange types.

For content-based routing, people often use:

Topic Exchange
Headers Exchange

Example:

Producer

↓

Headers Exchange

↓

Check Headers

↓

Queue A

Queue B

Queue C

Headers like:

Country = India

Priority = High

determine where the message goes.

3. Kafka

Kafka itself doesn't inspect message content.

Normally:

Producer

↓

Kafka Topic

↓

Consumers

Then:

Consumer

↓

Read Message

↓

if(country=="India")

↓

Process

Or you use:

Kafka Streams
ksqlDB

to route events into different topics.