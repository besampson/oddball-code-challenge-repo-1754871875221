# oddball-code-challenge-repo-1754871875221

# DevOps Automation Challenge

## Problem Description
Your task is to automate the deployment of a simple web application onto an AWS environment using Infrastructure as Code (IaC) tools, CI/CD pipelines, and containerization.

## Requirements
1. Use Terraform to describe and manage the AWS infrastructure that the web application will be hosted on. This should include at least an EC2 instance and an RDS instance. 
2. Create a Dockerfile for the web application. The application can be a simple "Hello, World!" app written in a language of your choice.
3. Write a CI/CD pipeline using Github Actions that will build a Docker image of the web application, push it to a Docker registry, and update the application on the EC2 instance whenever there is a new commit on the `main` branch.
4. Write an Ansible playbook that sets up the EC2 instance to run the Docker image. 
5. Document your work in a README. The README should include instructions on how to run your code, what each piece of your code does, and any assumptions you made while working on this challenge.

## Technical Specifications
- AWS resources should be managed using Terraform.
- Use Github Actions for your CI/CD pipeline.
- Use Docker for containerization.
- Use Ansible to set up the EC2 instance.
- The application must be hosted on an EC2 instance and connected to an RDS instance.
- The application should automatically update whenever there is a new commit on the `main` branch.

## Evaluation Criteria
We will be evaluating your submission based on the following:
- Quality of the Terraform code and Ansible playbook
- Functionality of the CI/CD pipeline
- Use of Docker and containerization best practices
- Clarity and completeness of the README
- Overall approach to automating the deployment process

## Submission Instructions
Please fork this repository and submit a pull request when you have completed the challenge. Include your README in the root directory of your project. We look forward to reviewing your submission!