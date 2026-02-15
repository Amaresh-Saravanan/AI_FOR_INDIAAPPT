# PCGenius – Design Document

## 1. System Overview

PCGenius is a cloud-based AI system designed to assist showroom salespeople using a tablet application.

The system uses AI to generate customer profiles, match inventory, compare prices, and recommend products.

---

## 2. System Architecture

The system consists of the following components:

### Frontend Layer

Salesperson Tablet Application

Technology:
- Flutter or React Native

Responsibilities:
- Collect customer requirements
- Display laptop recommendations
- Show price comparisons
- Show EMI options
- Display accessory suggestions

---

### API Layer

API Gateway

Responsibilities:
- Receive requests from tablet app
- Route requests to backend services
- Manage secure communication

---

### Backend Layer

AWS Lambda

Responsibilities:
- Execute business logic
- Process customer input
- Communicate with AI engine
- Fetch inventory data
- Call external pricing APIs

---

### AI Layer

Amazon Bedrock

Responsibilities:
- Generate customer profile
- Interpret customer requirements
- Provide intelligent recommendations
- Assist in objection handling

---

### Database Layer

DynamoDB

Responsibilities:
- Store inventory data
- Store product information
- Store session data

---

### Storage Layer

AWS S3

Responsibilities:
- Store images
- Store performance charts

---

### External Integration Layer

External APIs (Amazon and Flipkart)

Responsibilities:
- Fetch real-time online pricing
- Enable price comparison

---

## 3. System Workflow

Step 1:
Salesperson enters customer requirements using tablet app

Step 2:
Request is sent to API Gateway

Step 3:
API Gateway sends request to AWS Lambda

Step 4:
Lambda sends request to Amazon Bedrock to generate AI customer profile

Step 5:
Lambda fetches matching laptops from DynamoDB

Step 6:
Lambda fetches online pricing from external APIs

Step 7:
Lambda sends results back to tablet app

Step 8:
Tablet app displays recommendations, EMI, and accessory suggestions

---

## 4. Key Design Features

AI-driven recommendation system

Real-time price comparison

Cloud-based scalable architecture

Serverless backend

Cross-platform frontend

Fast and scalable database

---

## 5. Technology Stack

Frontend:
- Flutter or React Native

Backend:
- AWS Lambda
- API Gateway

AI:
- Amazon Bedrock

Database:
- DynamoDB

Storage:
- AWS S3

External APIs:
- Amazon API
- Flipkart API

