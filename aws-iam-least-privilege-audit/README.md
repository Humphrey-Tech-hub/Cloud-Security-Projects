# Project objective
## Understanding IAM Policies and Policy Structures

AWS Permission Evaluation

<img width="799" height="580" alt="image" src="https://github.com/user-attachments/assets/530c4169-0051-4892-928f-01cc648c16ee" />

#### Simplified decision process
    1. AWS authenticates the requesting principal.
    2. AWS identifies the applicable policies and request context.
    3. AWS checks applicable policies for explicit deny.
    4. AWS evaluates the relevant allow permissions and limiting policy types.
    5. The request is allowed or denied.
    
#### Remember these rules
    - Default: Requests are implicitly denied unless permitted.
    - Explicit Allow: Grants permission subject to other applicable policy controls.
    - Explicit Deny: Overrides an applicable Allow.
    - Permissions boundary: Limits the maximum permissions an identity-based policy can grant.
    - Trust policy: Determines who or what can assume a role; it does not define the role's workload permissions by itself.
    
### Least-privilege IAM audit
    Scenario
    You are a cloud security engineer at a company. A developer needs access to read files from one designated S3 bucket, but should not be able to upload, delete or read files from other buckets.
    
    Your task is to create a policy, simulate permissions and prove that access is restricted.

## The restricted S3 policy
_**policies/s3-read-only-policy.json**_
Policy Allows reading my-s3-bucket objects.

## Policy simulator
    In IAM:
        1. Open the policy you created.
        2. Use the IAM Policy Simulator to test the S3 policy permissions.
        3. Select S3 actions.
        4. Test these actions against the resource ARN shown.
    Analyse the policy
        Look at the policy and answer:
            - Is the Action restricted?
            - Is the Resource restricted?
            - Does it contain *?
            - Could another policy grant more access?
            - Could the bucket's resource policy change the effective access?
            - Is the policy granting object access but not bucket listing?
            - What would happen if this policy were attached to an administrator?

## Risky Permissions
<img width="759" height="298" alt="image" src="https://github.com/user-attachments/assets/1190f90c-82dd-40c3-9876-fda5e9bdec2c" />

    While evaluation such policies your finds should cover:
        1. Why is Resource: "*" significant?
        2. What risks do iam:*, ec2:* and s3:* create?
        3. Why could unrestricted IAM permissions be especially dangerous?
        4. What principle has been violated?
        5. How would you reduce the permissions?
        6. What tools or AWS features would you use to verify the reduction?


## Permissions Analysis
Create an IAM Role and attached an S3 Read only permission policy
<img width="1658" height="580" alt="image" src="https://github.com/user-attachments/assets/76fca6d7-8666-4d6c-ba3b-a407ac67a13e" />

Testing Actions:
    ListAllMyBuckets
    ListBucket

<img width="1640" height="564" alt="image" src="https://github.com/user-attachments/assets/7d01e7f9-59b1-4970-b670-fad6c6f1db97" />

## Remediation recommendations
An overly broad IAM permissions may enable an identity to modify security controls, change permissions or interact with sensitive resources. The exact attack path depends on the permitted actions, resource conditions, trust relationships and the rest of the environment.
_**ALWAYS STRIVE TO MAINTAIN LEAST PRIVILEGE ACCESS ACROSS YOUR AWS/CLOUD ENVIROMENT.**_
