Looking into CMS on NodeJS, see [[CMS on NodeJS]], led me to play around with blacksmith.

Get started, verify that the tests can be rendered:

```
git clone https://github.com/flatiron/blacksmith.git
cd blacksmith
npm install
ls test/fixtures/docsite/public
./bin/blacksmith test/fixtures/docsite
ls test/fixtures/docsite/public
```

Then render the blog also:

```
./bin/blacksmith test/fixtures/blog
ls test/fixtures/blog/public
```

ISSUE: The links in index.html are all broken. I've created an issue for this.

Frameworks used by blacksmith:

* http://flatironjs.org/
* https://github.com/flatiron/plates
* https://github.com/chjj/marked

