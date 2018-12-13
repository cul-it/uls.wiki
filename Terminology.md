### Here are definitions for commonly used terms:

**Upstream:** A repository that acts as a parent for another repository, like Pantheon's WordPress Upstream. The next two definitions are specific types of Upstreams.

**Custom Upstream:** A repository restricted to members of an organization, containing a common codebase for new sites. This type of repository is a child repository to Pantheon's core upstreams (WordPress, Drupal 8, Drupal 7) and acts as a parent for site level repositories.

**Public Upstream:** A repository that is open to all Pantheon users which contains a common codebase for new sites, like Panopoly.

**Repository: ** A collection of files packaged in a single directory under version control.

**Remote Repository: ** A central version control location, e.g. residing on GitHub or Bitbucket.

**Upstream Updates: ** Code changes that are made once in a parent (upstream) repository, then applied "downstream" to child repositories. This is how Pantheon's one-click updates work.

**Site Repository: ** Child repository where upstream updates are applied and site specific customizations are tracked, like your site's codebase on Pantheon.