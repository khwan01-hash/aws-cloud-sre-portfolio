# AWS S3 Security Lab – Hands-on Notes

## 1. Lab Overview

**Project:** AWS S3 Secure Storage & IAM Least-Privilege Access  
**Date:** December 3, 2026  
**AWS Services:** Amazon S3, AWS IAM  
**Region:** us-east-1 (N. Virginia)

This lab focuses on securing Amazon S3 storage, managing object versions, and implementing IAM permissions based on the principle of least privilege.

## 2. Lab Objectives

- Create and configure an Amazon S3 bucket.
- Enable Block Public Access.
- Configure S3 server-side encryption.
- Enable S3 Bucket Versioning.
- Create an IAM policy with limited S3 permissions.
- Upload objects and verify object versions.
- Review IAM permissions and access restrictions.

## 3. Implementation Notes

### Task 1 – Create S3 Bucket

Created an S3 bucket for the security lab.

Key activities:
- Created a dedicated S3 bucket.
- Selected the AWS Region.
- Reviewed bucket properties and configuration.

Evidence: `**Evidence: S3 Bucket Created**

![S3 Bucket Created](screenshots/01-s3-bucket-created.webp.png)`

### Task 2 – Configure S3 Encryption

Reviewed the bucket's default encryption configuration.

Observed configuration:
- Encryption type: SSE-S3 (Amazon S3 managed keys).
- Server-side encryption is automatically applied to new objects.

Evidence: `**Evidence: S3 Bucket Created**

![S3 Bucket Created](screenshots/02-s3-encryption-sse-s3.webp.png) `

### Task 3 – Create IAM Least-Privilege Policy

Created a customer-managed IAM policy to provide limited access to the lab S3 bucket.

The policy included:
- `s3:ListBucket`
- `s3:GetBucketVersioning`
- `s3:GetObject`
- `s3:GetObjectVersion`
- `s3:PutObject`

The policy separated bucket-level and object-level permissions and restricted resources to the intended bucket.

Evidence: ![S3 Bucket Created](screenshots/03-iam-least-privilege-policy.webp.png) `

### Task 4 – Upload S3 Objects

Uploaded text report files to the S3 bucket.

Verified:
- Object names and sizes.
- Upload timestamps.
- Object properties.
- S3 object details.

Evidence:![S3 Bucket Created](screenshots/04-s3-object-upload.webp.png) `

### Task 5 – Enable S3 Bucket Versioning

Enabled S3 Bucket Versioning to preserve multiple versions of objects.

Uploaded an updated report file and verified that S3 retained multiple versions.

Observed:
- Version 1: 150 successful jobs.
- Version 2: 148 successful jobs.

This demonstrates how S3 Versioning helps preserve previous object versions and supports recovery.

Evidence: ![S3 Bucket Created](screenshots/05-s3-versioning-enabled.webp.png) `

### Task 6 – Verify Object Version History

Reviewed the object version history in the S3 console.

Verified that multiple versions of the same object were retained after uploading an updated file.

Evidence: ![S3 Bucket Created](screenshots/06-s3-object-version-history.png) `

### Task 7 – Review Block Public Access

Reviewed the S3 bucket's Block Public Access settings.

Observed:
- Block all public access: ON.
- All four individual Block Public Access settings enabled.

This configuration helps prevent unintended public access to the bucket and its objects.

Evidence: ![S3 Bucket Created](screenshots/07-s3-block-public-access.webp.png) `

## 4. IAM Permission Troubleshooting

During the IAM policy attachment process, an explicit deny was encountered.

The AWS authorization details indicated that the role was not authorized to perform:

`iam:AttachRolePolicy`

The authorization details showed an explicit deny in an identity-based policy.

The existing IAM permissions were reviewed to understand the restriction. The IAM role's resource permissions were not modified.

**Result:** Policy creation and attachment were separate operations. The customer-managed policy was created successfully, but attachment to the restricted lab role was denied.

## 5. Key Learnings

Through this lab, I gained hands-on experience with:

- Amazon S3 bucket configuration.
- S3 server-side encryption.
- S3 Bucket Versioning.
- IAM policies and least-privilege permissions.
- Bucket-level vs. object-level permissions.
- Block Public Access configuration.
- Troubleshooting IAM Explicit Deny errors.
- Verifying object versions and recovery capabilities.

## 6. Conclusion

This lab provided practical experience in securing Amazon S3 storage and understanding AWS IAM permission boundaries.

One important takeaway is that creating an IAM policy does not automatically grant permissions to an IAM role. Explicit Deny rules can override Allow permissions and prevent policy attachment.

The lab also demonstrated how S3 Versioning helps maintain historical object versions and how Block Public Access reduces the risk of unintended exposure.

**Status:** Core S3 security configurations completed. IAM policy attachment restriction documented for further review.
