## About AWS KMS
AWS Key Management Service (KMS) gives you centralized control over the encryption keys used to protect your data.  AWS KMS is integrated with AWS services making it easy to encrypt data you store in these services and control access to the keys that decrypt it.  AWS KMS also enables developer to easily add encryption functionality to their application code either directly through encrypt and decrypt service APIs or through its integration with the AWS Encryption SDK.

**KMS Architecture**
AWS KMS includes a web interface through the AWS Management Console, command line interface, and RESTful API operations to request cryptographic operations of a distributed fleet of FIPS 140-2 validated hardware security modules (HSM). The AWS Key Management Service HSM is a multichip standalone hardware cryptographic appliance designed to provide dedicated cryptographic functions to meet the security and scalability requirements of AWS KMS. You can establish your own HSM-based cryptographic hierarchy under keys that you manage as customer master keys (CMKs). These keys are made available only on the HSMs for the necessary cycles needed to process your cryptographic request. You can create multiple CMKs, each represented by its key ID. You can define access controls on who can manage and/or use CMKs by creating a policy that is attached to the key. This allows you to define application-specific uses for your keys for each API operation.
 
AWS KMS is a tiered service consisting of web-facing KMS hosts and a tier of HSMs. The grouping of these tiered hosts forms the AWS KMS stack. All requests to AWS KMS must be made over the Transport Layer Security protocol (TLS) and terminate on an AWS KMS host. AWS KMS hosts only allow TLS with a ciphersuite that provides perfect forward secrecy. The AWS KMS hosts use protocols and procedures defined within this whitepaper to fulfill those requests through the HSMs. AWS KMS authenticates and authorizes your requests using the same credential and policy mechanisms that are available for all other AWS API operations, including AWS Identity and Access Management (IAM).

## KMS Key Hierarchy

**Two-tiered hierarchy for keys**
* Data keys used to encrypt customer data
* Customer master keys (CMKs) protect data keys
* CMK policies control access to data
* All activity associated with CMKs is logged
  
**Benefits**
* Envelope encryption avoids managing data keys
* Encrypted data keys stored with encrypted objects
* Well suited to encrypt large data objects
* Enables local key caching for high I/O operations

## Server-Side Encryption (S3-Example)
**Encryption/Decryption Process**
1. Plaintext Data is sent to S3
1. S3 sends a request to KMS to generate a data key
1. KMS sends the data key to S3 along with another data key encrypted using the CMK public key
1. S3 encrypts the Plaintext data using the clear data key, stores the ciphertext at rest along with the encrypted data key.
1. S3 retrieves both the ciphertext and encrypted data key to start decryption process
1. S3 sends the encrypted data key to KMS to decrypt
1. KMS sends the data key to S3
1. S3 uses the data key to decrypt ciphertext
 
  KMS never stores the data.

## Key Types

**Algorithms **
Type	 Size	Algorithm	Padding	Digest	Description 
Symmetric	256	AES	GCM		 Advanced Encryption Standard (AES) algorithm in Galois/Counter Mode (GCM), known as AES-GCM with a 256-bit secret key.
Asymmetric	 	 	 	 	 
Sign/Verify	 	 	 	 	 
Wrapper	2048	RSA	OAEP	SHA256	RSA encryption algorithm with Optimal Asymmetric Encryption Padding (OAEP) with the SHA-256 hash function
Wrapper	2048	RSA	OAEP	SHA1	RSA encryption algorithm with Optimal Asymmetric Encryption Padding (OAEP) with the SHA-1 hash function
Wrapper	2048	RSA	PKCS1		RSA encryption algorithm with the padding format defined in PKCS#1 version 1.5

**KMS Cryptographic details:** https://docs.aws.amazon.com/kms/latest/developerguide/crypto-intro.html

## Supported Services

**Definitions**
Type of CMK	Can view	Can manage	Used only for my AWS account
AWS owned CMK	No	No	No
AWS managed CMK	Yes	No	Yes
Customer managed CMK	Yes	Yes	Yes

* **Server-Side Encryption with AWS owned CMK (SSE-Default)** – AWS owned CMKs are not in your AWS account. They are part of a collection of CMKs that AWS owns and manages for use in multiple AWS accounts. AWS services can use AWS owned CMKs to protect your data. You cannot view, manage, or use AWS owned CMKs, or audit their use. However, you do not need to do any work or change any programs to protect the keys that encrypt your data.
* **Server-Side Encryption with AWS managed CMK (SSE-KMS)** – AWS managed CMKs are CMKs in your account that are created, managed, and used on your behalf by an AWS service that integrates with AWS KMS. You can identify AWS managed CMKs by their aliases, which have the format aws/service-name, such as aws/redshift. You can view the AWS managed CMKs in your account, view their key policies, and audit their use in AWS CloudTrail logs. However, you cannot manage these CMKs or change their permissions. And, you cannot use AWS managed CMKs in cryptographic operations directly; the service that creates them uses them on your behalf.
* **Server-Side Encryption with Customer managed CMK (SSE-C)** – Customer managed CMKs are CMKs in your AWS account that you create, own, and manage. You have full control over these CMKs, including establishing and maintaining their key policies, IAM policies, and grants, enabling and disabling them, rotating their cryptographic material, adding tags, creating aliases that refer to the CMK, and scheduling the CMKs for deletion. You can use your customer managed CMKs in cryptographic operations and audit their use in AWS CloudTrail logs. In addition, many AWS services that integrate with AWS KMS let you specify a customer managed CMK to protect the data that they store and manage for you.

KMS Supported Services
Storage	SSE-Default	SSE-KMS	SSE-C
S3	 	 	 
EBS	 	 	 
Compute			
Lambda	 	 	 
Database			
RDS	 	 	 
DynamoDB	 	 	 
RedShift	 	 	 
Analytics			
EMR	 	 	 
Messaging			
SES	 	 	 
Business Productivity			
 Workmail	  	  	  
 Management Tools	 	 	 
 CloudTrail	  	  	  
 Application Services			
 Elastic Transcoder	  	  	  
 Desktop & App Streaming			
 Workspace	  	  	  
 Security, Identity & Compliance			
 Secret Manager	  	  	  

**Full list of KMS supported services:** https://aws.amazon.com/kms/features/#AWS_Service_Integration

## CMK Key Rotation
You can use the AWS KMS console or the AWS KMS API to enable and disable automatic key rotation and view the rotation status of any Customer managed CMK.
When you enable automatic key rotation, AWS KMS rotates the CMK 365 days (1yr) after the enable data and every 365 days thereafter.

Type of CMK	Key Rotation	Can manage Rotation
AWS owned CMK	3yrs (1095 days)	No
AWS managed CMK	3yrs (1095 days)	No
Customer managed CMK	1yr (365 days)	No

Note, when you first create a Customer managed CMK by default key rotation is disabled. 

**Full details on Key Rotation:** https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html

## Supported Regions
**Americas**
Service	Northern Virginia	Ohio	Oregon	Northern California	Montreal	Sao Paulo	GovCloud (US-West)	 GovCloud (US-East)
AWS KMS	 	 	 	 	 	 	 	  
**Europe/Middle East/Africa**
Service	Ireland	Frankfurt	London	Paris	Stockholm
AWS KMS	 	 	 	 	 
**Asia Pacific**
Service	Singapore	Tokyo	Osaka**	Sydney	Seoul	Mumbai	Beijing*	Ningxia*
AWS KMS	 	 	 	 	 	 	 	 
* AWS China Regions: Customers who wish to use the China Regions are required to sign up for a separate set of account credentials unique to China services.
** Asia Pacific (Osaka) Local Region: This region requires that customers request access through a sales representative

**KMS Endpoints:** https://docs.aws.amazon.com/general/latest/gr/rande.html#kms_region
**AWS Regional Product Services:** https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/

## Logging

AWS KMS is integrated with AWS CloudTrail, which provides you the ability to audit who used which keys, on which resources and when.  Each request you make to AWS KMS is recorded in a log file that is delivered to the Amazon S3 bucket that you specified when you enable AWS CloudTrail.  The information recorded includes details of the user, time, date, API action and, when relevant, the key used.

## Costs

With AWS KMS, you pay only for what you use, there is no minimum fee.  There are no set-up fees or commitments to being using the service.  At the end of the month, your credit card will automatically be charged for that month's usage.
Each customer master key (CKM) that you create in AWS Key Management Service (KMS), regardless of whether you use it with KMS-generated key material or key material imported by you, costs $1/month until you delete it.  For a CMK with key material generated by KMS, if you opt-in to have the CKM automatically rotated each year, each newly rotated version will raise the cost of the CMK by $1/month.  KMS retains and manages each previous version of the CMK to ensure you can decrypt older data.

You are not charged for the following:
* Creation and storage of AWS managed CMKs, which are automatically created on your behalf when you first attempt to encrypt a resource in a supported AWS service.
* CMKs that are scheduled for deletion.  If you cancel the deletion during the waiting period, the CMK will incur charges as though it was never scheduled for deletion.
* Data keys, which are created by GenerateDataKey and GenerateDataKeyWithoutPlaintext API requests.  You are charged for these API requests per the usage pricing discussed below whether you make these API requests directly or they are made on your behalf by an integrated AWS service.  You are not charged an ongoing monthly fee for the data keys themselves as they are neither stored nor managed by KMs.

 AWS KMS provides a free tier of 20,000 requests/month calculated across all regions that KMS is available.

Each API request to the AWS Key Management Service (outside of the free tier) costs:
* $0.03 per 10,000 requests or $0.04 per 10,000 requests if used under a GovCloud region.

**KMS Pricing Details:** https://aws.amazon.com/kms/pricing/ 

## SLA
In the event AWS KMS does not meet the Service Commitment, you will be eligible to receive a Service Credit as described below.
Monthly Uptime Percentage	Service Credit Percentage
Less than 99.9% but greater or equal to 99.0%	10%
Less than 99.0%	25%

**SLA Details:** https://aws.amazon.com/kms/sla/

## Compliance
Security and quality controls in AWS KMS have been validated and certified by the following compliance schemes:
* AWS Service Organization Controls (SOC 1, SOC 2, and SOC 3) Reports. You can download a copy of these reports from AWS Artifact.
* PCI DSS Level 1. For more details on PCI DSS compliant services in AWS, you can read the PCI DSS FAQs.
* ISO 27001. For more details on ISO 27001 compliant services in AWS, you can read the ISO 27001 FAQs.
* ISO 27017. For more details on ISO 27017 compliant services in AWS, you can read the ISO-27017 FAQs.
* ISO 27018. For more details on ISO 27018 compliant services in AWS, you can read the ISO-27018 FAQs.
* ISO 9001. For more details on ISO 9001 compliant services in AWS, you can read the ISO-9001 FAQs.
* FIPS 140-2. The AWS KMS cryptographic module running firmware version 1.4.4 is validated at FIPS 140-2 Level 2 overall with Level 3 for several other categories, including physical security. For more details, you can view the FIPS 140-2 certificate for AWS KMS HSM along with the associated Security Policy.
* FedRAMP. You can get more details on AWS FedRAMP compliance at FedRAMP Compliance.
* HIPAA. For more details, you can visit the HIPAA Compliance page.

**KSM Compliance details:** https://aws.amazon.com/kms/features/#Compliance 

## Resources
* **AWS KMS Deep Dive:** https://d0.awsstatic.com/whitepapers/KMS-Cryptographic-Details.pdf
