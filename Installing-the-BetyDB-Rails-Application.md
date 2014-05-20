[If you are a Pecan developer, you may want to use the notes in the [Pecan Wiki](https://github.com/PecanProject/pecan/wiki/Installing-PEcAn#installing-bety) instead of or in addition to the notes below.]


# Prerequisites

1. Git
2. Ruby 1.9.1 (higher versions probably work as well); if you doing Rails development or if you are using Ruby for outside of BetyDB, you may want to install RVM so that you can easily switch between Rails versions and Gem sets
3. PostgreSQL (see [Installing and Configuring PostgreSQL](Installing-PostgreSQL) for information on installing and configuring PostgreSQL)
4. Apache web server (optional; developers in particular can simply use the built-in Rails server)

In addition, the scripts below assume you have a working Bash shell.  (Windows users might be able to use Cygwin or some other some other port of Linux tools.)

# Installing the Rails Application

```bash
sudo -s

# install bety
cd /usr/local

# Developers who will be submitting Git pull requests should make a fork of bety.git on GitHub and then
# replace the URL below with the address of their own copy:
git clone https://github.com/PecanProject/bety.git

# install gems
cd bety
gem install bundler # not needed if you already have bundler
bundle install
exit
```

and configure BETY

```bash
INSTALLATION_DIRECTORY=/usr/local # Rails developers in particular may want to change this.
sudo -s     # Comment this out if you are installing under your home directory.
cd $INSTALLATION_DIRECTORY/bety

# create folders for upload folders
mkdir paperclip/files paperclip/file_names   # -- do we need this?
chmod 777 paperclip/files paperclip/file_names   # -- do we need this?

# create folder for log files
mkdir log
touch log/production.log
chmod 0666 log/production.log

# fix configuration for vm
cp config/additional_environment_vm.rb config/additional_environment.rb
chmod go+w /usr/local/bety/public/javascripts/cache/

# setup bety database configuration
cat > config/database.yml << EOF
production:
#  adapter: mysql2
  adapter: postgresql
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

########### STOP HERE IF NOT USING APACHE ################
# configure apache
ln -s $INSTALLATION_DIRECTORY/bety/public /var/www/bety

cat > /etc/apache2/conf.d/bety << EOF
PassengerRuby /usr/bin/ruby1.9.1
RailsEnv production
RailsBaseURI /bety
<Directory /var/www/bety>
   Options FollowSymLinks
   AllowOverride None
   Order allow,deny
   Allow from all
</Directory>
EOF
/etc/init.d/apache2 restart

# drop out of root
exit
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
