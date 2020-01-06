## Limits

AWS KMS resources have limits that apply to each region and each AWS account. Some limits apply to all resources. Others apply only to resources that you create, but not to resources that AWS services create in your account. Resources that you use, but that aren't in your AWS account, such as AWS owned CMKs, do not count against these limits

| Resource | Default Limit | Applies To | 
| :---:    | :---:         | :---:        | 
| Customer Master Keys (CMKs)   | 1000        | Customer managed CMKs       | 
| Aliases  | 1100        | Customer created aliases       |
| Key Policy Document Size   | 32KB (32,768 byes)       | Customer managed CMKs & AWS managed CMKs     |
| Grants per CMK   | 2500        | Customer managed CMKs       |
| Grants given principal per CMK   | 500        | Customer managed CMKs & AWS managed CMKs       |
| Requests per second   | See table below        | Customer managed CMKs & AWS managed CMKs       |

If you need to exceed these limits, please visit the AWS Support Center and create a case.

## Customer Master Keys (CMKs)
You can have up to 1000 customer managed CMKs in each Region of your AWS account. This limit applies to all customer managed CMKs regardless of their key state. AWS managed CMKs and AWS owned CMKs do not count against this limit.

## Aliases
You can create up to 1100 aliases in each region of your account.  Aliases that AWS creates in your account, such as aws/<service-name>, do not count against this limit.
An alias is a display name that you can map to a CMK.  Each alias is mapped to exactly one CMK and multiple aliases can map to the same CMK. 

## Key Policy Documentation Size
The maximum length of each key policy document is 32 KB (32,768 bytes). If the document exceeds this length, operations that use the key policy document to set or change the key policy fail. If you must exceed this limit, create a support case.
A key policy document is a collection of policy statements in JSON format. The statements in the key policy document determine who has permission to use the CMK and how they can use it. You may also use IAM policies and grants to control access to the CMK, but every CMK must have a key policy document

## Grants per CMK
Each customer managed CMK can have up to 2500 grants, including the grants created by AWS services that are integrated with AWS KMS.  This limit does not apply to AWS managed CMKs.
One effect of this limit is that you cannot create more than 2500 resources that use the same CMKs.  For example, you cannot create more than 2500 encrypted EBS volumes that use the same CMK.
Grants are an alternative to key policy.  They are advanced mechanisms for specifying permissions. 
Grants for a given principal per CMK
For a given CMK, no more than 500 grants can specify the same grantee principal.  This limit applies to all CMKs, including AWS managed CMKs.  This effectively means that you can have no more than 500 encrypted EBS volumes per EC2 instance for a given CMK. 

## Request per Second
AWS KMS throttles API requests at different limits depending on the API operation.  Throttling means that AWS KMS rejects an otherwise valid request because the request exceeds the limit for the number of request per second.
The following table list each API operation and the point at which AWS KMS throttles requests for that operation:

| API Operation | Requests per second limit | 
| :---:         | :---:                     |
| Decrypt, Encrypt, GenerateDataKey, GenerateDataKeyWithoutPlaintext, GenerateRandom, ReEncrypt  | 5500 (shared), 10,000 (shared) only in the following regions: • US East (N. Virginia), us-east-1, • US West (Oregon), us-west-2, • EU (Ireland), eu-west-1 400 (shared) for each custom key store. |
| CancelKeyDeletion          | 5 |
| CreateAlias                | 5 |
| CreateGrant                | 50 |
| CreateKey                  | 5 |
| DeleteAlias                | 5 |
| DeleteImportedKeyMaterial  | 5 |
| DescribeKey                | 50 |
| DisableKey                 | 5 |
| DisableKeyRotation         | 5 |
| EnableKey                  | 5 |
| EnableKeyRotation          | 5 |
| GetKeyPolicy               | 30 |
| GetKeyRotationStatus       | 30 |
| GetParametersForImport     | .25 (AWS KMS throttles requests when the rate is more than 1 per 4 seconds) |
| ImportKeyMaterial          | 5 |
| ListAliases                | 5 |
| ListGrants                 | 5 |
| ListKeyPolicies            | 5 |
| ListKeys                   | 5 |
| ListResourceTags           | 5 |
| ListRetirableGrants        | 5 |
| PutKeyPolicies             | 5 |
| RetireGrant                | 15 |
| RevokeGrant                | 15 |
| ScheduleKeyDeletion        | 5 |
| TagResource                | 5 |
| UntagResource              | 5 |
| UpdateAlias                | 5 |
| UpdateKeyDescription       | 5 |

## Resources
**AWS KMS Limits:** https://docs.aws.amazon.com/kms/latest/developerguide/limits.html