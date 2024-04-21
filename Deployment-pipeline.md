# Steps
1. Push to `master`
1. Release PR is raised automatically
1. Merge the release PR
1. New versions tagged and packages published
1. Applications deployed based on new tags

## `api`
_Tag trigger: `@quoll/api@*`_

1. Build Docker image
2. Push to Docker repository
3. Deploy to cloud

### Notes for build and push Docker image
* https://github.com/docker/build-push-action
* See example workflow and specify the input `file: packages/api/Dockerfile`
* Use the workflow reference for the image tag https://github.com/orgs/community/discussions/26686
* Parse the git tag from `@quoll/api/0.0.0` to `0.0.0`. Image tags have a [strict syntax](https://ktomk.github.io/pipelines/doc/DOCKER-NAME-TAG.html#tag-name).

# Notes
* Can't use the default `GITHUB_TOKEN` if the intention is to trigger one workflow as a side effect of another, e.g. workflow A creates a git tag then workflow B is triggered on the creation of that tag.
  * See [here](https://docs.github.com/en/actions/using-workflows/triggering-a-workflow#triggering-a-workflow-from-a-workflow). It's intentional.
  * Workaround is to use a personal access token.