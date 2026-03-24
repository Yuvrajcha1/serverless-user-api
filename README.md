# ⚡ Serverless User Data API (AWS)

## 📌 Overview

This project is a serverless backend application built using AWS services. It provides a REST API to collect and store user data in a scalable and cost-effective way.

---

## 🏗️ Architecture

User → API Gateway → Lambda → DynamoDB

---

## 🛠️ Services Used

* AWS Lambda
* API Gateway (HTTP API)
* DynamoDB
* IAM

---

## 🚀 Features

* Create REST API endpoint
* Accept user data (name, email)
* Store data in DynamoDB
* Fully serverless architecture
* Scalable and cost-efficient

---

## 🌐 API Endpoint

POST /submit

Example:

```
https://your-api-url/submit
```

---

## 🧪 Sample Request

```json
{
  "name": "Yuvraj",
  "email": "test@gmail.com"
}
```

---

## 📸 Screenshots

(Add screenshots of API Gateway, Lambda, and DynamoDB)

---

## 📚 What I Learned

* Building serverless applications on AWS
* Integrating API Gateway with Lambda
* Handling JSON requests in backend
* Storing structured data in DynamoDB
