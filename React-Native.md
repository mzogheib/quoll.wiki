⚠️ WIP ⚠️ 
# Installation
1. First, add `nohoist` for the React Native packages. See [here](https://classic.yarnpkg.com/blog/2018/02/15/nohoist/).
```json
{
  "workspaces": {
    "packages": [
      "packages/*"
    ],
    "nohoist": [
      "**/react-native",
      "**/react-native/**"
    ]
  }
}
```
2. Follow all instructions at [here](https://reactnative.dev/docs/environment-setup) for the base installation. Note the following:
    - Name cannot be in kebab-case. See [here](https://github.com/react-native-community/cli/issues/818). So choose snake_case.
    - `--directory client-mobile` to install into directory named `client-mobile`. Otherwise it will install into `client_mobile`, which is not consistent with other directory names. 
    - `--pm yarn` to use Yarn. Otherwise a `package-lock.json` will be created.
```sh
cd packages
npx react-native@latest init client_mobile --pm yarn --directory client-mobile
```
3. Be sure to run the steps to install Bundler and CocoaPods.
```sh
cd ios
bundle install
bundle exec pod install
```
