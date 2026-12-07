# CDW MarketShop | AWS Cloud Engineering Portfolio

![AWS Cloud Engineering Portfolio](social-preview.png)

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900)
![Terraform](https://img.shields.io/badge/Terraform-IaC-844FBA)
![JavaScript](https://img.shields.io/badge/JavaScript-Development-F7DF1E)
![React Native](https://img.shields.io/badge/React_Native-Expo-61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933)
![Vercel](https://img.shields.io/badge/Vercel-Deployment-000000)
![Tests](https://img.shields.io/badge/Tests-77%2F77_passed-22C55E)

**Live Portfolio:** https://cdw-aws-portfolio.vercel.app/


## Project Overview

CDW MarketShop is a cloud-integrated marketplace application developed using AWS serverless technologies, REST APIs, and modern web development tools.

This portfolio documents the cloud architecture, integrations, and technical challenges addressed during development.

## AWS Technologies

- AWS Lambda — Serverless backend services
- Amazon API Gateway — HTTP API integration
- Amazon S3 — Product image storage
- AWS IAM — Resource permissions
- Amazon Cognito — User authentication
- Amazon DynamoDB — Application data storage
- Terraform — Infrastructure as Code

## Additional Technologies

- JavaScript and Node.js
- React Native and Expo
- REST APIs
- Stripe Checkout and webhooks
- Git and GitHub
- Vercel

## Key Engineering Work

### Serverless Development
Developed Lambda-based backend functionality for marketplace operations.

### API Integration
Connected frontend applications with AWS backend services using REST APIs.

### Cloud Storage
Implemented S3 image upload and retrieval workflows.

### Infrastructure as Code
Configured AWS resources using Terraform.

### Payment Integration
Integrated Stripe Checkout and webhook processing with order management.

### Troubleshooting
Investigated and resolved API connectivity, CORS, authentication, and deployment issues.


## Cloud Security & Infrastructure Reliability

Infrastructure and security assessment completed on December 7, 2026.

| Engineering Metric | Result |
|---|---|
| Automated regression and security tests | 77/77 passed |
| DynamoDB point-in-time recovery | 35 days configured |
| AWS regions | eu-central-1 and us-east-1 |
| Terraform infrastructure drift | No changes detected |

### Identity and Access Security

- Cognito-based authentication and verified user identities.
- Seller ownership validation using authenticated user IDs.
- Protected product editing and deletion workflows.
- Checkout validation and API response privacy improvements.
- IAM-based resource access controls.

### Disaster Recovery

- Point-in-time recovery enabled for both Products and Orders DynamoDB tables.
- Configured a 35-day recovery window.
- Preserved existing historical application records.

### Infrastructure as Code

- AWS infrastructure managed using Terraform.
- Terraform configuration formatting and validation completed.
- Full Terraform plan reported no infrastructure changes.

### Automated Testing

- 73 application regression and security tests passed.
- 4 source-level order security tests passed.
- Tested publishing retries, cancellation, pagination and checkout validation.

### Monitoring and Reliability

- Amazon CloudWatch logging and image validation alarms.
- Amazon SQS failure handling.
- Amazon SNS notifications.
- AWS budget monitoring.

### Data Integrity

- Audited historical product and order identity records.
- Preserved legacy records without assigning unverified ownership.
- Improved authenticated identity handling in newer workflows.

### Assessment Limitations

Database recovery protection is configured, but a controlled
database restoration test remains a future task.
Automated test results do not represent a comprehensive
live production security assessment.

## Multi-Region AWS Infrastructure

| AWS Region | Infrastructure |
|---|---|
| Europe - Frankfurt (eu-central-1) | API Gateway, Products Lambda, DynamoDB Products, S3 and image validation |
| US East - Northern Virginia (us-east-1) | Cognito, Orders Lambda, DynamoDB Orders, SES, SNS and SQS |

## Architecture Overview

CDW MarketShop uses a serverless cloud architecture
distributed across two AWS regions.

- **Frontend:** React Native and Expo, hosted on Vercel.
- **Authentication:** Amazon Cognito.
- **Backend:** AWS Lambda, API Gateway and Lambda Function URLs.
- **Storage:** Amazon S3 and DynamoDB.
- **Payments:** Stripe Checkout and webhook processing.
- **Security:** IAM permissions and authenticated ownership validation.
- **Monitoring:** Amazon CloudWatch, SNS and SQS.
- **Infrastructure:** Terraform Infrastructure as Code.
- **Disaster Recovery:** DynamoDB point-in-time recovery.

The architecture diagram below illustrates the major
cloud services and their logical relationships.

## Portfolio Scope

This repository contains project documentation and architecture summaries.

Production credentials, private configuration, and the original application's Git history are not included.

## AWS Architecture Diagram

```mermaid
flowchart TD
    UI["React Native / Expo Frontend"]

    subgraph VERCEL["Vercel"]
        WEB["Web Hosting"]
        CHECKOUT["Checkout API"]
        WEBHOOK["Stripe Webhook API"]
    end

    subgraph EU["AWS Europe - Frankfurt"]
        API["Amazon API Gateway"]
        PRODUCTS["Products Lambda"]
        PDB["DynamoDB Products"]
        S3["Amazon S3"]
        VALIDATION["Image Validation"]
    end

    subgraph US["AWS US East - Northern Virginia"]
        AUTH["Amazon Cognito"]
        ORDERS["Orders Lambda"]
        ODB["DynamoDB Orders"]
        SES["Amazon SES"]
        SNS["Amazon SNS"]
        SQS["Amazon SQS"]
    end

    STRIPE["Stripe Payments"]
    CW["Amazon CloudWatch"]
    TF["Terraform Infrastructure"]
    IAM["AWS IAM"]
    PITR["35-Day PITR"]
    BUDGET["AWS Budgets"]

    WEB --> UI
    UI --> AUTH
    UI --> API
    UI --> ORDERS
    UI --> CHECKOUT

    API --> PRODUCTS
    PRODUCTS --> PDB
    PRODUCTS --> S3
    S3 --> VALIDATION

    CHECKOUT --> STRIPE
    STRIPE --> WEBHOOK
    WEBHOOK --> ORDERS
    ORDERS --> ODB

    PRODUCTS -.-> CW
    ORDERS -.-> CW
    VALIDATION -.-> CW

    PITR -.-> PDB
    PITR -.-> ODB

    TF -.-> EU
    TF -.-> US
    TF -.-> IAM
    TF -.-> BUDGET

    classDef frontend fill:#1565C0,color:#fff
    classDef aws fill:#FF9900,color:#111
    classDef terraform fill:#844FBA,color:#fff
    classDef payment fill:#635BFF,color:#fff
    classDef security fill:#087F5B,color:#fff

    class UI,WEB frontend
    class API,PRODUCTS,PDB,S3,VALIDATION,ORDERS,ODB,SES,SNS,SQS,CW,BUDGET aws
    class TF terraform
    class STRIPE,CHECKOUT,WEBHOOK payment
    class AUTH,IAM,PITR security
```

*Logical architecture showing major services and regional resource groupings. Some integrations use Lambda Function URLs. Not every resource or dependency is represented.*


## Project Screenshots

### 1. CDW MarketShop Homepage
The marketplace frontend provides an interface
for browsing, buying, and selling products.

![CDW MarketShop Homepage](Screenshot%202026-08-05%20at%2012.41.06.png)

### 2. Seller Dashboard
A seller management interface for viewing
listings, orders, messages, reviews, and revenue.

![Seller Dashboard](Screenshot%202026-08-11%20at%2020.32.05.png)

### 3. Product Upload Interface
Product listing form supporting multiple
product images and item details.

![Product Upload](Screenshot%202026-08-11%20at%2020.24.00.png)
