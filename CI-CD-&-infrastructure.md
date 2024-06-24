# Summary

- GitHub Actions for CI/CD
- Terraform for deploying AWS resources
  - Terraform Cloud for the backend
  - Source is in another private repo

# Authenticating with AWS via Open ID Connect (OIDC)

- Avoid long lived AWS keys stored in Terraform Cloud or GitHub
- Instead, authenticate via an OIDC provider
- Basic steps:
  1. Create the OIDC provider in IAM
  1. Create the role in IAM
  1. Add permission policies to the role, e.g. permission to create ECR repositories
  1. Add a trust policy to the role that allows the provider to assume the role
  1. Add the role's ARN to your provider, e.g. as an env variable or workflow input
- Given that this is a one time setup it can be done via the AWS and Terraform UIs
- Guides
  - [Terraform Cloud](https://aws.amazon.com/blogs/apn/simplify-and-secure-terraform-workflows-on-aws-with-dynamic-provider-credentials/)
  - [GitHub](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)

## Example trust policies

- Replace all the `<...>` with your values
- The condition values can be wildcards `*` to allow all, e.g. `run_phase:*`

### Terraform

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
          "app.terraform.io:sub": "organization:<ORGANIZATION>:project:<PROJECT>:workspace:<WORKSPACE>:run_phase:<RUN-PHASE>"
        }
      }
    }
  ]
}
```

### GitHub

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<ACCOUNT-ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:<ORGANIZATION>/<REPO>:<BRANCH>"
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

### Notes for build and push Docker image

- https://github.com/docker/build-push-action
- See example workflow and specify the input `file: packages/api/Dockerfile`
- Use the workflow reference for the image tag https://github.com/orgs/community/discussions/26686
- Parse the git tag from `@quoll/api/0.0.0` to `0.0.0`. Image tags have a [strict syntax](https://ktomk.github.io/pipelines/doc/DOCKER-NAME-TAG.html#tag-name).

### Run the latest image

1. Log in to EC2 instance via EC2 Instance Connect
2. Create/update the `.env`, `nginx.conf` and `docker-compose.yaml` files in the `app` directory
3. Get the ECR credentials (it has an IAM role that has the permission to do this)
    ```sh
    aws ecr get-login-password --region <REGION> | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com
    ```
4. Stop the existing image if running
    ```sh
    docker ps # get the container id
    docker stop <ID>
    ```
5. Run the latest image
    ```sh
    cd app
    docker-compose up -d
    ```

# Notes

- Can't use the default `GITHUB_TOKEN` if the intention is to trigger one workflow as a side effect of another, e.g. workflow A creates a git tag then workflow B is triggered on the creation of that tag.
  - See [here](https://docs.github.com/en/actions/using-workflows/triggering-a-workflow#triggering-a-workflow-from-a-workflow). It's intentional.
  - Workaround is to use a personal access token.
