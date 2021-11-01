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

[How to](https://zimmergren.net/building-an-asp-net-5-web-application-net-core-and-host-it-in-the-heroku-cloud/)