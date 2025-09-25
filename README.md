# Task 2: Jenkins CI/CD Pipeline Implementation

## Project Overview
This project demonstrates a Jenkins CI/CD pipeline for a Node.js application. The pipeline automates the process of building, testing, and deploying the application.

## Jenkins Pipeline Stages

### 1. Checkout Code
- Automatically clones the source code from GitHub repository
- Ensures the latest version is used for building

### 2. Install Dependencies
- Installs all required Node.js packages (Express.js, etc.)
- Uses npm install to download dependencies

### 3. Run Tests
- Executes the application test suite
- Validates that the code works correctly
- Ensures quality before deployment

### 4. Build & Deploy
- Packages the application for deployment
- Deploys to the target environment
- Runs health checks to verify deployment

## Files Included

### Jenkinsfile
The main pipeline definition file that contains:
- Pipeline configuration using Declarative Syntax
- 4 main stages of CI/CD process
- Error handling and logging
- Post-build actions

### pipeline-demo.sh
A demonstration script that simulates the Jenkins pipeline execution locally.

## How to Use

### In Jenkins:
1. Create a new Pipeline job in Jenkins
2. Set the pipeline definition to "Pipeline script from SCM"
3. Use the repository URL: https://github.com/aqibkhan8/nodejs-demo-appp
4. Set the script path to Jenkinsfile
5. Save and run the pipeline

### Local Demonstration:
```bash
chmod +x pipeline-demo.sh
./pipeline-demo.sh
