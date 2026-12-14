# upstart-aws-iam-least-privilege
AWS IAM permission policies demonstrating role-based access control and least privilege for a Student Management Web Application.


 
## 1. Project Overview

This project demonstrates AWS Identity and Access Management (IAM) and the Principle of Least Privilege for a Cloud-Based Student Management Web Application.

The objective is to provide different levels of access to application services, developers, and document management staff while maintaining security.

## 2. AWS Services Used

- Amazon EC2 – Hosts the web application.
- Amazon RDS (MySQL) – Stores student information.
- Amazon S3 – Stores student documents.
- Amazon CloudWatch – Monitors application logs.
- Amazon VPC – Provides network isolation.
- AWS IAM – Controls access to AWS resources.

**AWS Region:** Asia Pacific (Mumbai) – ap-south-1

## 3. IAM Permission Policies

### Role 1: EC2 Application Role

**Purpose:** Allows the application running on EC2 to access application documents and publish application logs.

**Permissions:**
- List objects under the designated S3 prefix.
- Upload application documents.
- Download application documents.
- Publish application logs to a specified CloudWatch log stream.

**Cannot:**
- Delete documents.
- Access other S3 buckets.
- Modify EC2 or RDS resources.
- Modify IAM users, roles, or policies.

### Role 2: Developer Read-Only Role

**Purpose:** Allows developers to inspect application logs for troubleshooting.

**Permissions:**
- Read CloudWatch log events.
- Filter application log events.

**Cannot:**
- Upload, download, or delete student documents.
- Modify application infrastructure.
- Create or delete log streams.
- Modify IAM policies or roles.

### Role 3: Document Manager Role

**Purpose:** Allows authorized staff to manage student documents.

**Permissions:**
- List student-upload folders.
- Upload student documents.
- Download student documents.

**Cannot:**
- Delete student documents.
- Access application-generated documents.
- Access other S3 buckets.
- Modify EC2, RDS, or IAM resources.

## 4. Least Privilege Implementation

The following security practices are implemented:

- Specific IAM actions are used instead of unrestricted wildcard actions.
- S3 permissions are restricted to designated object prefixes.
- CloudWatch access is restricted to a specific log group and stream.
- Different roles are created for different responsibilities.
- No unnecessary administrative permissions are granted.
- Trust policies are separated from permission policies.

## 5. Repository Structure

```text
upstart-aws-iam-least-privilege/
│
├── policies/
│   ├── ec2-application-policy.json
│   ├── developer-readonly-policy.json
│   └── document-manager-policy.json
│
├── trust-policies/
│   ├── ec2-application-trust-policy.json
│   ├── developer-readonly-trust-policy.json
│   └── document-manager-trust-policy.json
│
└── README.md
```

## 6. Configuration Notes

This repository contains policy templates.

- YOUR_BUCKET_NAME is a placeholder for the actual S3 bucket name.
- YOUR_ACCOUNT_ID is a placeholder for the AWS account ID.
- Resource ARNs must be updated before deployment.
- The CloudWatch log group and stream must exist before the application uses the policy.

No live AWS resources were deployed as part of this exercise.

## 7. Validation

The JSON policy documents should be validated using AWS IAM Access Analyzer before deployment.

The policies are designed to follow the principle of least privilege by granting only the permissions required for each role.

## 8. Conclusion

This project demonstrates role-based access control using AWS IAM.

By separating application, developer, and document management permissions, the design helps protect application resources and student information while reducing unnecessary access.
