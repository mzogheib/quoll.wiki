# Steps
1. Push to `master`
2. Release PR is raised automatically
3. Merge the release PR
4. New versions tagged and packages published
5. Applications deployed based on new tags

# Notes
* Can't use the default `GITHUB_TOKEN` if the intention is to trigger one workflow as a side effect of another, e.g. workflow A creates a git tag then workflow B is triggered on the creation of that tag.
  * See [here](https://docs.github.com/en/actions/using-workflows/triggering-a-workflow#triggering-a-workflow-from-a-workflow). It's intentional.
  * Workaround is to use a personal access token.