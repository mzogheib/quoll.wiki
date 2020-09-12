## Prerequisits
* Install `heroku` globally and login
```
npm install -g heroku
heroku login
```

## Initial Setup

1. Create an app for each package:
   ```
   heroku create quoll-<package-name> --remote heroku-quoll-<package-name>
   ```
2. Add a Procfile for each, with:
   ```
   web: node server.js
   ```
3. Add buildpacks. One for monorepo, one for node (the monorepo one needs to be "defined first")
   ```
   heroku buildpacks:add -a <package-name> https://github.com/lstoll/heroku-buildpack-monorepo
   heroku buildpacks:add -a <package-name> https://github.com/heroku/heroku-buildpack-nodejs
   ```
   https://elements.heroku.com/buildpacks/heroku/heroku-buildpack-nodejs
   https://elements.heroku.com/buildpacks/lstoll/heroku-buildpack-monorepo
4. Then add this config variable to each app `APP_BASE=packages/<package-name>`
5. Make some changes and commit them
6. Deploy to Heroku

   ```
   # If on master
   git push heroku-quoll-<package-name> master

   # If another branch
   git push heroku-quoll-<package-name> another-branch:master
   ```

7. For some reason `api` needs to manually start the server...? https://stackoverflow.com/questions/11405826/error-h14-no-web-processes-running-deploy-on-heroku
   ```
   heroku ps:scale web=1 --remote heroku-quoll-api
   ```

### References

- https://medium.com/inato/how-to-setup-heroku-with-yarn-workspaces-d8eac0db0256
- https://michaellin.me/deploy-multiple-apps-in-monorepo-to-heroku/
- https://jaketrent.com/post/deploy-lerna-packages-heroku/

## After a `git clone` to a new machine or folder
1. First, check your remotes. If a heroku remote(s) already exists then ... deal with it
```
git remote -v
```
2. Set up the remotes
```
git remote add heroku-quoll-api https://git.heroku.com/quoll-api.git
git remote add heroku-quoll-client https://git.heroku.com/quoll-client.git
```
3. Go through the deploy step above as normal

### References
- https://stackoverflow.com/a/50569565