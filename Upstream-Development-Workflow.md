[About Git Remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)

Pantheon lets us insert a GitHub repo between their upstream and our Pantheon sites, so we can insert code into multiple sites from one place. The Pantheon version of the wordpress code is a remote of our GitHub repo, and our sites Pantheon repo is a remote of our GitHub repo (this last bit you have to set up manually if you want to use it - see [Merge Conflict Resolution on this page](https://pantheon.io/docs/core-updates/#merge-conflict-resolution)).

[Pantheon document about Custom Upstreams](https://pantheon.io/docs/custom-upstream/)

Our Custom Upstream is in [cul-it/uls](https://github.com/cul-it/uls). It is set up to use [Composer](https://getcomposer.org/) with a [nested doc-root](https://pantheon.io/docs/nested-docroot/). I'd like to discuss using [Circle CI](https://circleci.com/product/).

[Pantheon document about Composer Workflows](https://pantheon.io/docs/composer/)

There are now 3 sites using our custom remote.
* [library-cornell-edu](https://dashboard.pantheon.io/sites/1f29c9f5-b7f5-433b-b81b-24efbea4d257) The future Unified Library Site
* [uls-psl](https://dashboard.pantheon.io/sites/07cf8819-fa92-44f0-b3e7-b8d5b656a54d) The future Physical Sciences Library site.
* [upstream-library-cornell-edu](https://dashboard.pantheon.io/sites/e640ac70-a2e8-421a-a753-86025f24e509) the site we use for upstream development.

Without [Circle CI](https://circleci.com/product/), I propose we update our Custom Upstream this way:
* Each developer makes a [multidev environment](https://pantheon.io/docs/multidev/) on upstream-library-cornell-edu
* Suppose your multidev was named banana
* Make a lando environment to code/test in
    * make a development directory and go to it
    * > lando init pantheon
    * Which site? should be upstream-library-cornell-edu
    * > lando switch banana
    * lando swiches to the git branch banana and does a lando pull
    * > composer update
    * composer pulls lots code into /vendor
    * do your development
    * > lando push
    * this updates the banana multidev in Pantheon so you can show your work
* Move the updated code into a branch in our custom upstream
    * create a branch in (cul-it/uls)[https://github.com/cul-it/uls] called banana   
    * go to your development directory
        * > git remote add custom-upstream https://github.com/cul-it/uls.git
        * > git fetch custom-upstream
        * > git branch -a
        * you should see your branch of cul-it/uls listed like remotes/custom-upstream/banana
        * > git checkout custom-upstream/banana
        * > git merge origin/banana -m 'my updates for banana'
        * > git checkout origin/banana
    * go to (cul-it/uls)[https://github.com/cul-it/uls]
    * open a pull request for banana