# Installation

1. Follow all instructions at [here](https://reactnative.dev/docs/environment-setup) for the base installation. Note the following:
   - Name cannot be in kebab-case. See [here](https://github.com/react-native-community/cli/issues/818). So choose snake_case.
   - `--directory client-mobile` to install into directory named `client-mobile`. Otherwise it will install into `client_mobile`, which is not consistent with other directory names.
   - `--pm yarn` to use Yarn. Otherwise a `package-lock.json` will be created.

```sh
cd packages
npx react-native@latest init client_mobile --pm yarn --directory client-mobile
```

2. React Native needs extra care in a monorepo. Do the following:

   - Do not hoist any of its dependencies by adding this to `client-mobile/package.json`
     ```json
     "installConfig": {
       "hoistingLimits": "workspaces"
     }
     ```
   - Watch the root folder in order to import packages from within the monorepo
     ```js
     // metro.config.js
     const config = {
       watchFolders: [path.resolve(__dirname, "../..")],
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

# Local development

## Android

- If running a local api, e.g. on `http://localhost:3001`, the emulator needs access to that port.
- See [here](https://linuxcommandlibrary.com/man/adb-reverse) and [here](https://blog.grio.com/2015/07/android-tip-adb-reverse.html).

```sh
adb reverse tcp:3001 tcp:3001
```

# Troubleshooting

## Clean up

- iOS

```sh
cd ios
rm -rf build/ Pods/
bundle install
bundle exec pod install
```

- Android

```sh
cd android
./gradlew clean
```

- NPM

```sh
yarn clean-node-modules
yarn
```

## Cannot find node

- After a reinstall of Node.js using nvm the iOS project may be looking for the node binary in an old location
- This will lead to a build failure in Xcode with something like

```sh
/usr/local/bin/node: No such file or directory
```

- To fix this, find the new location and specify it in `.xcode.env.local`

```sh
which node
/Users/yourname/.nvm/versions/node/v18.20.3/bin/node

// copy the output into .xcode.env.local
export NODE_BINARY=/Users/yourname/.nvm/versions/node/v18.20.3/bin/node
```