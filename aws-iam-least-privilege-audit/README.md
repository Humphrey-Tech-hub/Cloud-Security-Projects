## Project objective
    Understanding IAM Policies and Policy Structures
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
    Least-privilege IAM audit
    


IAM concepts covered
The restricted S3 policy
Policy simulator test cases
Results and evidence
Excessive-permission analysis
Remediation recommendations
Lessons learned
