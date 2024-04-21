# Steps
1. Push to `master`
1. Release PR is raised automatically
1. Merge the release PR
1. New versions tagged and packages published
1. Applications deployed based on new tags

## `api`
_Tag trigger: `@quoll/api@*`_

1. Build Docker image
2. Publish to Docker repository
3. Deploy to cloud

### Notes
* https://github.com/docker/build-push-action
* See example workflow and specify the input `file: packages/api/Dockerfile`
* Use the workflow reference for the image tag https://github.com/orgs/community/discussions/26686

# Notes
* Can't use the default `GITHUB_TOKEN` if the intention is to trigger one workflow as a side effect of another, e.g. workflow A creates a git tag then workflow B is triggered on the creation of that tag.
  * See [here](https://docs.github.com/en/actions/using-workflows/triggering-a-workflow#triggering-a-workflow-from-a-workflow). It's intentional.
  * Workaround is to use a personal access token.