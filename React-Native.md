# Installation
1. Follow all instructions at [here](https://reactnative.dev/docs/environment-setup) for the base installation. Note the following:
    - Name cannot be in kebab-case. See [here](https://github.com/react-native-community/cli/issues/818). So choose snake_case.
    - `--directory client-mobile` to install into directory named `client-mobile`. Otherwise it will install into `client_mobile`, which is not consistent with other directory names. 
    - `--pm yarn` to use Yarn. Otherwise a `package-lock.json` will be created.
```sh
cd packages
npx react-native@latest init client_mobile --pm yarn --directory client-mobile
```
2. To run in a monorepo the following metro config is required. Refer [here](https://metrobundler.dev/docs/configuration/#projectroot).
```js
// metro.config.js
const config = {
  projectRoot: path.resolve(appDir), // The root of the monorepo
  watchFolders: [path.resolve(appDir, "../../node_modules")],
};
```
3. Re-install (from the root directory)
```sh
yarn clean-node-modules
yarn
```
4. Run the following for the iOS build.
```sh
cd packages/client-mobile/ios
bundle install
bundle exec pod install
```
5. For Android, make sure all the right tools are installed and at the right version.
```sh
npx react-native doctor
```

# Workspace packages
* Workspace packages need to be added to `watchFolders` in order to develop locally.
```js
// metro.config.js
const config = {
  projectRoot: path.resolve(appDir),
  watchFolders: [
    path.resolve(appDir, "../../node_modules"),
    path.resolve(appDir, "../../node_modules/@quoll/your-package"),
  ],
};
```

# Troubleshooting
## Clean up
* iOS
```sh
cd ios
rm -rf build/ Pods/
bundle install
bundle exec pod install
```
* Android
```sh
cd android
./gradlew clean
```
* NPM
```sh
yarn clean-node-modules
yarn
```