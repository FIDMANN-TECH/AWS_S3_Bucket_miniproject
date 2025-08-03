# Secure and Scalable Data Storage with Amazon S3

## 👨‍💻 Author

**Name:** Omoghene Erubami  
**Date:** August 2025


## 📌 Project Overview

This project introduces the core concepts and hands-on implementation of Amazon S3 (Simple Storage Service) for efficient, scalable, and secure data storage. It focuses on the creation and management of S3 buckets, the application of security measures (Bucket Policies and ACLs), and the enhancement of data management through Versioning, Lifecycle Policies, and Cross-Region Replication.

> This project was implemented using a dedicated IAM user with limited S3 permissions for better security practices.


## 🧰 Tools & Services Used

- **Amazon Web Services (AWS)**
  - IAM
  - S3
- AWS Console
- Two AWS Regions ( `us-east-1` and `us-west-1`)
- Markdown for documentation


## ✅ Project Objectives

- Create and manage S3 buckets
- Apply security using Bucket Policies and ACLs
- Enable Versioning for object-level backups
- Implement Lifecycle Rules for automatic archival
- Set up Cross-Region Replication (CRR) for high availability



## 🧾 Steps and Implementation

### 1. Create an S3 Bucket


- Bucket name: `myfirstbucketaugust025, myfirstbucketaugust025backup`
- Region: `eu-north-1, us-west-1`


### 2. Set Bucket Policy

**Sample Bucket Policy:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Statement1",
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "s3:GetObject",
        "s3:GetObjectVersion"
      ],
      "Resource": "arn:aws:s3:::myfirstbucketaugust025/*"
    }
  ]
}
```


## 📚 Key Concepts Covered
Buckets and Objects
S3 Bucket Policy vs. ACL
Object Versioning
Lifecycle Management
Cross-Region Replication

## 🎓 Project Reflection
* Participants have gained hands-on experience with Amazon S3, a core service of AWS.

* They have managed S3 buckets and objects, learning concepts like versioning, permission management, and lifecycle policies.

* They practiced IAM creation, permissions delegation, and applied bucket-level security controls.

* These lessons are transferable across both education and industry, and especially useful in real-world scenarios.

* The project equipped participants with valuable skills applicable in cloud-based job roles and DevOps environments.



## Below are screenshots of workflow:
![s3-myfirstbucketaugust025-created](./img/01_s3_created.png)
![no-object-uploaded](./img/02_s3_No_object.png)
![file-upload](./img/03_s3_file_uploaded.png)
![bucket-versioning-disabled](./img/04_s3_versioning_disabled.png)
![bucket-version-enabled](./img/05_s3_versioning_enabled.png)
![display-verions](./img/06_s3_welcome_versions.png)
![file-version-content-displayed](./img/07_s3_welcome_version1.png)
![file-version-content-displayed1](./img/08_s3_welcome_version2.png)
![lifecycle-policy](./img/09_s3_arn_policy.png)
![lifecycle-config](./img/10_s3_lifecycle_config.png)
![second-s3-backup](./img/11_s3_backup_west_1.png)
![cross-region-replication](./img/12_cross_region_replication.png)
![second-backup-bucket-empty](./img/13_s3_backup_empty.png)
![testing](./img/14_testing_cross_region_replication.png)
![file-uploaded-source-bucket](./img/15_uploaded_file_source.png)
![testing-CRR-OK](./img/16_s3_backup_CRR_ok.png)