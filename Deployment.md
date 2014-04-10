It is a two-head environment:

* the "pre-prod" (staging) environment is https://staging.ruby-lang.org
* the production server is https://www.ruby-lang.org

The staging environment is protected by htaccess (`ruby` / `vit-core`) to prevent indexing by bots. It runs on the same hardware (same bay) than the production.
It is deployed automatically by Travis CI when commits are pushed to the master branch.

Deploying www.ruby-lang.org is achieved by any [editorial team](Team)'s member, pushing it to the remote repository on Heroku.

``` sh
git push heroku # makes it live!
```