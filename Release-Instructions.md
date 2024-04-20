1. Ensure you're logged in to the correct NPM account, e.g. set the following `~/.npmrc` file where `_authToken` is generated from your NPM account.
```sh
//registry.npmjs.org/:_authToken=npm_abcd1234
init-author-name=Your Name
``` 
2. Ensure all commits on `master` align to conventional commit rules (should be automatically enforced already)
3. Run `yarn release` from the root directory