
# 🛒 Serverless E-Commerce Website

A **fully serverless e-commerce web application** built using **AWS Services** — providing a scalable, cost-effective platform for product browsing, user authentication, and cart management.  
Users can view products publicly and register/login to manage their shopping cart.


## 🚀 Features

- **Serverless architecture** (no traditional servers)
- **User Registration & Login** using AWS Lambda + DynamoDB
- **JWT Authentication** for secure session handling
- **Product Listing** hosted on AWS S3
- **Add / Remove Cart Items** via API Gateway calls
- **Fully Static Frontend** (HTML, CSS, JS)


## 🧱 Tech Stack

| Layer          | Technology Used                            |
|----------------|--------------------------------------------|
| Frontend       | HTML, CSS, JavaScript                      |
| Backend        | AWS Lambda (Python)                        |
| Database       | AWS DynamoDB                               |
| API Management | AWS API Gateway                            |
| Authentication | JWT (JSON Web Token)                       |
| Hosting        | Amazon S3 (Static Website Hosting)         |
| IAM            | For role-based access to DynamoDB & Lambda |



## ⚙️ AWS Architecture Overview

    ┌───────────────┐
    │   Frontend    │
    │ (S3 Website)  │
    └──────┬────────┘
           │
           ▼
   ┌───────────────┐
   │ API Gateway   │
   └──────┬────────┘
          │
 ┌────────┼──────────┐
 ▼                   ▼
┌──────────────┐ ┌──────────────┐
│ RegisterUser │ │ LoginUser    │
│ (Lambda)     │ │ (Lambda)     │
└──────┬───────┘ └──────┬──────-┘
       │                │
       ▼                ▼
┌──────────────┐ ┌──────────────┐
│ DynamoDB     │ │ JWT Tokens   │
│ (Users)      │ │ Auth Layer   │
└──────────────┘ └──────────────┘


## 🧩 AWS Services Used

| Service                   | Purpose                                          |
|---------------------------|--------------------------------------------------|
| **Amazon S3**             | Host the static frontend website                 |
| **Amazon API Gateway**    | Expose REST APIs for register/login/cart         |
| **AWS Lambda**            | Backend logic for authentication & data handling |
| **Amazon DynamoDB**       | Store user credentials & cart data               |
| **AWS IAM**               | Define Lambda execution roles & access policies  |
| **JWT Layer**             | Handle secure token generation & validation      |


## 🧰 Setup Steps

### 1. Frontend Deployment
- Upload all frontend files to an **S3 bucket**
- Enable **Static Website Hosting**
- Note down your **S3 Website Endpoint**

### 2. DynamoDB Tables
Create two tables:
- `Users` — partition key: `email`
- `Cart` — partition key: `userEmail`

### 3. Lambda Functions
Create the following functions:
- `registerUser` (store user data in DynamoDB)
- `loginUser` (verify user and generate JWT)
- `addToCart` / `removeFromCart` (optional next phase)

Attach these policies:
- `AmazonDynamoDBFullAccess`
- `AWSLambdaBasicExecutionRole`

### 4. Add JWT Layer
Attach the public layer ARN for **PyJWT**:


### 5. Create API Gateway Endpoints
| Method | Resource  | Lambda       |
|--------|-----------|--------------|
| POST   | /register | registerUser |
| POST   | /login    | loginUser    |

Enable **CORS** for each method and **deploy the API**.

### 6. Update Frontend
In `/js/auth.js`, replace:
```js
const BASE_URL = "YOUR_API_GATEWAY_URL";


