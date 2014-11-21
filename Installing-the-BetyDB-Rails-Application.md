[Note: This guide is aimed at Rails developers and testers.  If you are a Pecan developer, you may want to use the notes in the [Pecan Wiki](https://github.com/PecanProject/pecan/wiki/Installing-PEcAn#installing-bety) instead of or in addition to the notes below.]


# Prerequisites

1. Git
2. Ruby 1.9.1 (Ruby >= 2.0 causes errors, [gh-141](https://github.com/PecanProject/bety/issues/141)); if you are doing Rails development or if you are using Ruby for outside of BETYdb, you may want to install RVM so that you can easily switch between Rails versions and Gem sets.
3. PostgreSQL with the PostGIS extension (see [Installing and Configuring PostgreSQL](Installing-PostgreSQL) for information on installing and configuring PostgreSQL)
4. Apache web server (optional; developers in particular can simply use the built-in Rails server)

In addition, the scripts below assume you have a working Bash shell.  (Windows users might be able to use Cygwin or some other some other port of Linux tools.)

# Installing the Rails Application

Run these commands to get the Rails code and the Ruby Gems that it uses:

```bash

# This can be any place you have write permissions for, probably something under your home directory:
INSTALLATION_DIRECTORY=~/projects

# install bety
cd $INSTALLATION_DIRECTORY

# Developers who will be submitting Git pull requests should make a fork of bety.git on GitHub and then
# replace the URL below with the address of their own copy:
git clone https://github.com/PecanProject/bety.git

# install gems
cd bety
gem install bundler # not needed if you already have bundler
bundle install # Use the --without option to avoid installing certain groups of Gems; see below.
exit
```
[Note: If you can't or don't wish to install the capybara-webkit gem, you can comment it out in the Gemfile before running bundle install.]

Then configure BETY using the following commands:

```bash
cd $INSTALLATION_DIRECTORY/bety

# setup bety database configuration
cat > config/database.yml << EOF
development:
  adapter: postgis
  encoding: utf-8
  reconnect: false
  database: bety
  pool: 5
  username: bety
  password: bety
EOF

# setup login tokens
cat > config/initializers/site_keys.rb << EOF
REST_AUTH_SITE_KEY         = 'thisisnotasecret'
REST_AUTH_DIGEST_STRETCHES = 10
EOF
```

# Installing the Database

In the `script` directory of the bety Rails installation, find and run the update.psql.sh script:

```
./update.psql.sh
```

This script assumes:
*  you don't have a PostgreSQL database named `bety` that you want to keep (_it will erase it if it exists!_) 
* either (a) you are working on a Mac and are authorized for password-less access to the PostgreSQL command-line tools (dropdb, createdb, psql) as yourself, or 
    (b) you are _not_ working on a Mac but you _are_ authorized to run `sudo -u postgres ...` and user postgres has password-less access to the PostgreSQL command-line tools (usually the case by default on these systems).

# Updating / Syncing the database

See instructions [[Updating-BETY]]

# Starting the BetyDB Rails Web Application

1. cd to the bety directory, the directory you cloned the Rails code to.
1. Run `rails s`.
1. You should now be able to visit the web application at http://localhost:3000.
1. To log in, use `Login: carya`, `Password: illinois`

