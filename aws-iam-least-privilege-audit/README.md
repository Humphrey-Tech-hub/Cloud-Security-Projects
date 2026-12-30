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
_**policies/s3-read-only-policy.json**___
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

Results and evidence
Excessive-permission analysis
Remediation recommendations
Lessons learned
