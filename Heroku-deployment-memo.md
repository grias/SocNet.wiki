Add remote:
```
heroku git:remote -a <heroku-project-name>
```

Add asp net core buildpack:
```
heroku buildpacks:set jincod/dotnetcore
```

Push to master:
```
git push heroku <deployed-branch>:master
```