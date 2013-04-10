Alongside the production server (http://www.ruby-lang.org), a preview of the website is available at http://ruby-lang.github.io.

Deploying ruby-lang.org is achieved by a simple command. A [few members](Team) are able to trigger deployment using the `rubylang` proxy user on the production server. The `master` branch is deployed using a [mina](http://nadarei.co/mina/) task:

```
mina deploy
```