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
  1. Add a trust policy to the role that allows Terraform Cloud to assume the role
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

# Pipeline steps

⚠️ WIP

1. Push to `master`
1. Workflow runs to raise a release PR
1. Workflow runs to run all tests
1. If tests pass, can merge the release PR
1. Workflow runs to create new application and packages and publish applicable packages
1. If new application tags created, workflow runs to build and push Docker images
1. If new images created, workflow runs to deploy to cloud

## `api`

_Tag trigger: `@quoll/api@*`_

1. Build Docker image
2. Push to Docker repository
3. Deploy to cloud

### Notes for build and push Docker image

- https://github.com/docker/build-push-action
- See example workflow and specify the input `file: packages/api/Dockerfile`
- Use the workflow reference for the image tag https://github.com/orgs/community/discussions/26686
- Parse the git tag from `@quoll/api/0.0.0` to `0.0.0`. Image tags have a [strict syntax](https://ktomk.github.io/pipelines/doc/DOCKER-NAME-TAG.html#tag-name).

# Notes

- Can't use the default `GITHUB_TOKEN` if the intention is to trigger one workflow as a side effect of another, e.g. workflow A creates a git tag then workflow B is triggered on the creation of that tag.
  - See [here](https://docs.github.com/en/actions/using-workflows/triggering-a-workflow#triggering-a-workflow-from-a-workflow). It's intentional.
  - Workaround is to use a personal access token.
