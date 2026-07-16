# Customer Accounts Microservice

[![CI workflow](https://github.com/CodeCraftsman-Jr/ci-cd-final-project/actions/workflows/workflow.yml/badge.svg)](https://github.com/CodeCraftsman-Jr/ci-cd-final-project/actions/workflows/workflow.yml)

## CI/CD Tools and Practices Final Project

This repository contains a Node.js/Express.js Customer Accounts (Counter) microservice for the Final Project of the Coursera course **CI/CD Tools and Practices**.

## Features

- RESTful API for managing customer accounts (counters)
- In-memory storage
- Comprehensive error handling
- Security middleware (Helmet, CORS)
- Logging middleware
- Full test coverage with Jest
- Docker support
- Health check endpoint
- CI/CD with GitHub Actions
- Kubernetes deployment ready

## API Endpoints

- `GET /` - Service information
- `GET /health` - Health check
- `GET /counters` - List all accounts
- `POST /counters/:name` - Create a new account
- `GET /counters/:name` - Read a specific account
- `PUT /counters/:name` - Update (increment) an account
- `DELETE /counters/:name` - Delete an account

## Setup

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Run the service:**
   ```bash
   npm start
   ```

3. **Run tests:**
   ```bash
   npm test
   ```

4. **Run lint:**
   ```bash
   npm run lint
   ```

## Docker

```bash
docker build -t counter-service .
docker run -p 8000:8000 counter-service
```

## CI/CD

This project uses GitHub Actions for continuous integration and Tekton for continuous deployment.
