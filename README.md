# AWS IAM Least Privilege – Student Management Web Application

## 1. Project Overview

This project demonstrates Role-Based Access Control (RBAC) and the Principle of Least Privilege using AWS Identity and Access Management (IAM).

The objective is to design separate IAM roles and permission policies for a Student Management Web Application so that each team member and application component receives only the permissions required to perform its responsibilities.

**AWS Region:** Asia Pacific (Mumbai) – ap-south-1

## 2. Application Architecture

The Student Management Web Application uses the following AWS services:

- **Amazon EC2:** Hosts the web application.
- **Amazon S3:** Stores application-generated documents and student uploads.
- **Amazon CloudWatch:** Collects and monitors application logs.
- **AWS IAM:** Controls access to AWS resources through roles and policies.

## 3. IAM Roles and Permissions

Three IAM roles are designed for this application.

### Role 1: EC2 Application Role

**Policy:** `ec2-application-policy.json`

**Responsibilities:**
- List application-generated documents in the designated S3 folder.
- Read and upload files in the application-generated folder.
- Create application log streams.
- Publish application logs to CloudWatch.

**Permissions deliberately not granted:**
- Cannot delete S3 objects.
- Cannot access unrelated S3 folders.
- Cannot delete CloudWatch log streams.
- Cannot administer IAM users, roles, or policies.

**Trust Policy:** Allows Amazon EC2 to assume this role.

### Role 2: Developer Read-Only Role

**Policy:** `developer-readonly-policy.json`

**Responsibilities:**
- View application log events.
- Filter and inspect application logs in CloudWatch.

**Permissions deliberately not granted:**
- Cannot modify or delete application logs.
- Cannot upload or modify S3 documents.
- Cannot access or modify IAM configurations.
- Cannot manage EC2 or RDS resources.

**Trust Policy:** Allows authorized identities in the AWS account to assume this role, subject to their own assume-role permissions.

### Role 3: Document Manager Role

**Policy:** `document-manager-policy.json`

**Responsibilities:**
- List student-uploaded documents.
- Read student-uploaded documents.
- Upload new student documents.

**Permissions deliberately not granted:**
- Cannot delete student documents.
- Cannot access the application-generated folder.
- Cannot modify CloudWatch logs.
- Cannot administer IAM or other AWS services.

**Trust Policy:** Allows authorized identities in the AWS account to assume this role, subject to their own assume-role permissions.

## 4. Repository Structure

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

## 5. Least Privilege Principles Applied

The following security practices are applied:

1. **Role-Based Access Control:** Separate roles are created for different responsibilities.
2. **Minimum Permissions:** Each role receives only the permissions needed for its tasks.
3. **Resource-Level Permissions:** Policies restrict access to specific S3 folders and CloudWatch log resources.
4. **No Wildcard Actions:** Broad wildcard actions such as `s3:*`, `logs:*`, and `iam:*` are avoided.
5. **Separation of Duties:** Developers, document managers, and application services have different permissions.
6. **Explicit Restrictions:** Sensitive operations such as deleting documents and managing IAM configurations are not granted.

## 6. Resource Configuration

The policies refer to the following AWS resources:

| Resource | Configuration |
|---|---|
| AWS Account ID | 074320628422 |
| AWS Region | ap-south-1 |
| S3 Bucket | student-management-docs-deepa-2026 |
| Application S3 Prefix | app-generated/ |
| Student Upload Prefix | student-uploads/ |
| CloudWatch Log Group | /student-management/app |
| CloudWatch Log Stream | application |

The S3 bucket has been created. The CloudWatch log group and log stream must be created before application logging can be used.

## 7. How to Use the Policies

1. Open the AWS Management Console.
2. Navigate to IAM → Policies.
3. Create customer-managed policies using the JSON files in the `policies/` folder.
4. Create IAM roles using the corresponding trust policies in the `trust-policies/` folder.
5. Attach the matching permission policy to each role.
6. For the EC2 Application Role, associate the role with the EC2 instance through an instance profile.
7. Grant only the designated users or roles permission to assume the Developer Read-Only and Document Manager roles.

## 8. Validation and Testing

All three customer-managed policies were checked using the AWS IAM policy editor.

**Policy validation results:**

| Policy | Security findings | Errors | Warnings | Suggestions |
|---|---:|---:|---:|---:|
| EC2-Application-Policy | 0 | 0 | 0 | 0 |
| Developer-ReadOnly-Policy | 0 | 0 | 0 | 0 |
| Document-Manager-Policy | 0 | 0 | 0 | 0 |

The following validation activities were performed:

- Checked JSON syntax in the IAM policy editor.
- Reviewed the policy validation results.
- Confirmed that all three policies showed zero reported findings.

**Further testing:**
- Verify that permitted actions work as expected.
- Verify that restricted actions are denied.
- Confirm that each role can access only its designated resources.

**Implementation Status:** Three customer-managed permission policies and three IAM roles have been created. The matching policies have been attached, trust relationships have been checked, and all three policies show zero findings in the IAM policy editor. Full application integration and runtime permission testing are pending.

## 9. Conclusion

This project demonstrates how AWS IAM can be used to implement secure access management through Role-Based Access Control and the Principle of Least Privilege.

By separating application, developer, and document-management responsibilities, the design reduces unnecessary permissions and helps protect application resources and student documents.

---

**Project:** UpStart Interns – Task 02  
**Topic:** AWS IAM and Least Privilege  
**Application:** Student Management Web Application
