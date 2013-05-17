The production server is http://www.ruby-lang.org. A testing "pre-prod" environment is available on this very server at http://staging.ruby-lang.org, protected by htaccess (`ruby` / `vit-core`) to prevent any indexing.

Deploying ruby-lang.org is achieved by any [editorial team](Team)'s member, using a [mina](http://nadarei.co/mina/) task which publishes the `master` branch :

``` sh
mina deploy # this deploys to staging
mina deploy:production # this makes it live!
```