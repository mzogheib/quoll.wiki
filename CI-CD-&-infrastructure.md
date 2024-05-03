# Summary

- GitHub Actions for CI/CD
- Terraform for deploying AWS resources
  - Terraform Cloud for the backend

# Authenticating Terraform + AWS

- Avoid long lived AWS keys stored in Terraform Cloud
- Instead, authenticate via an [OIDC provider](https://aws.amazon.com/blogs/apn/simplify-and-secure-terraform-workflows-on-aws-with-dynamic-provider-credentials/). Basic steps:
  1. Create the OIDC provider in IAM
  1. Create the role in IAM
  1. Add permission policies to the role, e.g. permission to create ECR repositories
  1. Add to the role a trust policy that allows Terraform Cloud to assume the role
  1. Add the role's ARN to Terraform Cloud as an env variable
- Given that this is a one time setup it can be done via the AWS and Terraform UIs

## Example trust policy

- Replace all the `<...>` with your values
- The Terraform values can be wildcards `*` to allow all, e.g. `run_phase:*`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<ACCOUNT-ID>:oidc-provider/app.terraform.io"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "app.terraform.io:aud": "aws.workload.identity"
        },
        "StringLike": {
          "app.terraform.io:sub": "organization:<ORGANIZATION>:project:<ORGANIZATION>:workspace:<ORGANIZATION>:run_phase:<RUN-PHASE>"
        }
      }
    }
  ]
}
```
