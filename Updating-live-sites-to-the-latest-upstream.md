- Go to Dev env and make sure site is in GIT mode
- Go to live environment
- Make a backup of the site
- Go to Test env, and click on the Database/File section on pantheon's left sidebar menu, so you copy DB and files (media) from live to test.
- Select Dev, and click on the Database/File section on pantheon's left sidebar menu.
- Update to the latest upstream.
- On your local, clone the DEV site (if you already have a local cloned site, make sure your pull to the latest
- Go to the folder of your local cloned site and run composer install
- Commit and push your changes
- Go to dev on pantheon and visit your development site.
- Review/update your site plugins
- Test your changes
- Go to test env
- Test your test env
- Deploy your changes
- Go to live env and deploy your changes
- Test live site

[work in progress]