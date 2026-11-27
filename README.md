# AWS Student Management System

## Project Overview

A cloud computing practice project for student management using Amazon DynamoDB, Node.js and Amazon EC2. This repository documents the deployment and GitHub upload workflow for the application.

## Technologies Used

- Amazon EC2 — Application hosting environment
- Amazon DynamoDB — NoSQL database
- Node.js and npm — Application runtime and dependency management
- HTML, CSS and JavaScript — Web interface technologies
- Git and GitHub — Version control and repository hosting

## Architecture

```
User / Web Browser
        |
        v
Amazon EC2 (Node.js Application)
        |
        v
Amazon DynamoDB
```

## Project Structure

```
Student-practice-lab/
├── public/             # Frontend files
├── server.js           # Application server
├── package.json        # Project dependencies
├── package-lock.json   # Dependency lock file
├── .gitignore          # Excluded local files
└── README.md           # Project documentation
```

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/rajeshwarideshmukh0303/Student-practice-lab.git
```

### 2. Open the project directory

```bash
cd Student-practice-lab
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure AWS DynamoDB

Configure the DynamoDB table, AWS region and any required environment variables according to the application source. Use an EC2 IAM role with appropriate DynamoDB permissions rather than hardcoded AWS keys.

### 5. Start the application

```bash
node server.js
```

Use the application port configured in the source code to access the web interface. Restrict EC2 security group access appropriately.

## Security Practices

- Keep .env, private keys and AWS credentials out of GitHub.
- Exclude node_modules/ from version control.
- Use least-privilege IAM permissions.
- Stop or delete unused AWS resources to avoid unnecessary charges.

## Learning Outcomes

- Working with an application on Amazon EC2.
- Understanding cloud application integration with DynamoDB.
- Installing Node.js dependencies on Linux.
- Using Git and GitHub for project documentation and version control.

## Repository Maintainer

**Rajeshwari Deshmukh**

GitHub: [rajeshwarideshmukh0303](https://github.com/rajeshwarideshmukh0303)

## Acknowledgements

Original training project: VSwaroop07/DynamoDBcode.

This repository is a learning and deployment practice project based on the instructor's source code. Original authorship is retained.
