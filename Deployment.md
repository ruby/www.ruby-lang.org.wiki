ruby-lang.org leverages a two-head environment:

* the "pre-prod" (staging) environment is https://staging-ruby-lang.herokuapp.com
* the production server is https://www.ruby-lang.org

The staging environment runs on the same hardware (same bay!) as the production.
It is deployed *automatically* by Heroku when commits are pushed to the master branch and tests are passing on Travis CI, so one never has to deploy on staging.

Deploying www.ruby-lang.org is achieved by any [editorial team](Team)'s member, simply by pushing to the remote repository on Heroku:

``` sh
git push heroku  # makes it live!
```

Or promote staging to production by [Heroku Pipelines](https://devcenter.heroku.com/articles/pipelines#promoting-from-the-heroku-cli) with `heroku` CLI:

```sh
heroku pipelines:promote -r staging -t www-ruby-lang
```

You need to set `staging` remote:

```sh
git remote add staging https://git.heroku.com/staging-ruby-lang.git
```