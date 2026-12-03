# Lessons Learned – Secure Amazon S3 Storage with IAM

## 1. What I Learned

- Learned how to create an Amazon S3 bucket.
- Understood how S3 Block Public Access helps prevent public exposure.
- Learned how to enable server-side encryption (SSE-S3).
- Understood how S3 Versioning preserves multiple versions of an object.
- Learned how to create an IAM policy following the principle of least privilege.

## 2. Hands-on Experience

- Created a private S3 bucket.
- Enabled default encryption and bucket versioning.
- Uploaded an EOD report file.
- Uploaded multiple versions and inspected version history.
- Created a customer-managed IAM policy to control S3 access.

## 3. Challenges and Lessons

- IAM policy permissions must specify the correct resources.
- Bucket-level actions and object-level actions require different ARN formats.
- Creating an IAM policy does not automatically grant permissions; the policy must be attached to an authorized IAM identity.
- AWS Lab environments may restrict IAM operations through explicit deny policies.

## 4. Key Takeaways

Security is not only about storing files in S3. It is also about controlling who can access the data, protecting objects from public exposure, and maintaining object history for recovery and auditing.

## 5. Future Improvements

- Practice IAM policy attachment in an environment where I have the required permissions.
- Explore S3 lifecycle policies.
- Learn how to restore previous object versions.
- Practice monitoring and auditing S3 access.
