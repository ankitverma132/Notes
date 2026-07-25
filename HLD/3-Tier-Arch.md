# **3-Tier Architecture**

What is 3-Tier Architecture?

A 3-tier architecture separates an application into three independent layers:

Presentation Layer (UI)
Business Logic Layer (Application)
Data Layer (Database)

Diagram
+------------------------+
|  Presentation Layer    |
| (React, Angular, HTML) |
+------------------------+
            │
            ▼
+------------------------+
| Business Logic Layer   |
| (Java, Spring Boot)    |
+------------------------+
            │
            ▼
+------------------------+
|      Data Layer        |
| (SQL, NoSQL Database)  |
+------------------------+


1. Presentation Layer

This is what users interact with.

Examples:

React
Next.js
Angular
Mobile App

Responsibilities:

Display UI
Take user input
Call backend APIs

Example:

Login Page

↓

POST /login
2. Business Logic Layer

This is the application's brain.

Example:

Login API

↓

Validate Username

↓

Validate Password

↓

Generate JWT

↓

Return Response

Responsibilities:

Business rules
Authentication
Authorization
Validation
Calling databases
Calling external services

Technologies:

Spring Boot
.NET
Node.js
Django
3. Data Layer

Stores application data.

Examples:

Azure SQL
PostgreSQL
MySQL
MongoDB

Responsibilities:

Store data
Retrieve data
Update/Delete data
Request Flow

Suppose a user wants to view a product.

User

↓

React UI

↓

Spring Boot API

↓

Azure SQL

↓

Spring Boot

↓

React

↓

User

Each layer has a specific responsibility.

Example in Your Tech Stack
User

↓

Next.js Frontend

↓

Spring Boot APIs (AKS)

↓

Azure SQL Database

This is a classic 3-tier architecture.

Advantages
✅ Separation of concerns
✅ Easier maintenance
✅ Independent development
✅ Better security (database isn't exposed directly)
✅ Each tier can be scaled independently

Example:

If backend traffic increases:

Frontend

2 Pods

Backend

10 Pods

Database

1 Server

You only scale the backend.


## For our application, the architecture should look like this:

                          Users
                            │
                            ▼
              Azure Front Door (+ WAF)
      (Global Load Balancer + Security + SSL)
                            │
          ┌─────────────────┴─────────────────┐
          ▼                                   ▼
  Next.js / React UI                  Next.js / React UI
 Azure App Service (East US)      Azure App Service (Central India)
          │                                   │
          └──────────────┬────────────────────┘
                         ▼
              Azure API Management
             (API Gateway)
     - Authentication
     - Rate Limiting
     - Request Validation
                         │
                         ▼
                     AKS Cluster
      ┌──────────────┬──────────────┬──────────────┐
      ▼              ▼              ▼              ▼
 Product Pods    Order Pods     User Pods    Payment Pods
      │
      ├──────────────► Azure Cache for Redis
      │
      ▼
          Azure SQL Database




                        Users
                          │
                          ▼
          Azure Front Door (Global Load Balancer)
        WAF • Health Checks • SSL • Region Routing
              │                           │
     ┌────────┴────────┐         ┌────────┴────────┐
     ▼                 ▼         ▼                 ▼
East US Region                 Central India Region

Next.js App Service            Next.js App Service
        │                              │
        ▼                              ▼
Azure API Management          Azure API Management
        │                              │
        ▼                              ▼
AKS Cluster                   AKS Cluster
(Product, Order, etc.)        (Product, Order, etc.)
        │                              │
        ▼                              ▼
Redis + SQL                  Redis + SQL



## Where are Security Rules?

They exist at multiple layers:

Azure Front Door
WAF
IP allow/deny lists
Geo-blocking
DDoS protection
HTTPS enforcement

↓

API Management
JWT validation
OAuth
API keys
Rate limiting
Request/response validation

↓

AKS
Network Policies
Kubernetes RBAC
Pod Security
Secrets (often from Azure Key Vault)


## Scaling
Global (Region-wise) Scaling

Azure Front Door distributes traffic.

                   Users
                      │
             Azure Front Door
             /               \
            ▼                 ▼
      East US AKS       Central India AKS

If East US becomes overloaded:

More traffic can be routed to Central India (depending on your routing policy).

If East US fails completely:

Front Door routes all traffic to Central India.
AKS Scaling

Within a region:

Product Service

2 Pods

↓

HPA

↓

10 Pods

Other services remain unchanged:

Order Service

2 Pods

Only the busy service scales.

Node Scaling

If there aren't enough nodes:

Node 1

Node 2

↓

Cluster Autoscaler

↓

Node 3

Node 4

The AKS cluster adds more worker nodes.



## Complete Flow
1. User clicks "View Product"

        │
        ▼

2. Browser sends request

https://myapp.com/products/101

        │
        ▼

3. Azure Front Door
   - WAF checks request
   - SSL termination
   - Chooses nearest healthy region
   (e.g. Central India)

        │
        ▼

4. Next.js App Service
   - Serves the UI
   - Browser already has the JavaScript

User clicks button

↓

JavaScript calls API

https://api.myapp.com/products/101

        │
        ▼

5. Azure Front Door (again, for API)
   - WAF
   - Region routing

        │
        ▼

6. Azure API Management
   - Validate JWT
   - Rate limiting
   - API key validation (if required)
   - Request validation
   - Logging

        │
        ▼

7. AKS Ingress / Kubernetes Service

Finds Product Service

        │
        ▼

8. Product Service Pods

           Service
        /     |      \
     Pod1   Pod2   Pod3



There are two common architectures.

Option 1 (Most Common) – Front Door is hit twice

Your UI and API use different domains.

Example:

UI  -> https://myapp.com

API -> https://api.myapp.com

Flow:

Browser

↓

GET https://myapp.com

↓

Azure Front Door

↓

App Service (Next.js)

↓

React loads

Now you click View Product.

React makes another request:

GET https://api.myapp.com/products/101

↓

Azure Front Door

↓

API Management

↓

AKS

So yes, Front Door is involved twice, because there are two separate HTTP requests.

Option 2 – Front Door hit once (Reverse Proxy)

Some companies configure Front Door like this:

https://myapp.com

Routes:

/

↓

App Service

/api/*

↓

API Management

Flow:

Browser

↓

myapp.com

↓

Azure Front Door
      │
      ├── /        → App Service
      │
      └── /api/*   → API Management

The browser still makes two requests:

GET / (load UI)
GET /api/products/101 (API)

But both go through the same Front Door endpoint.

Which is more common?

For enterprise Azure applications:

Users

↓

Azure Front Door

      │
      ├── UI → Azure App Service
      │
      └── API → API Management

Front Door acts as the single public entry point.

Interview Tip ⭐

If an interviewer asks:

"Does the request go through Front Door twice?"

A good answer is:

"The browser makes two separate requests: one to load the UI and another when the frontend calls the backend API. If both the UI and API are exposed through Azure Front Door, then both requests pass through Front Door. It's not the same request being processed twice—it's two independent HTTP requests."

This distinction is important:

One user action can generate multiple HTTP requests.
Front Door sits at the edge, so every external request typically passes through it.



"Where do Availability Zones fit into this architecture?"

You can answer:

"Availability Zones provide high availability within a single Azure region. An AKS cluster can span multiple Availability Zones, allowing Pods and nodes to be distributed across independent data centers. If one Availability Zone fails, Kubernetes continues serving traffic from Pods running in the remaining zones. For protection against an entire region failure, we deploy the application in multiple regions and use Azure Front Door to route traffic to a healthy region."