# Prerequisites

1. git
2. Ruby 1.9.1 (higher version probably work as well)
3. Apache web server (optional; developers in particular can simply use the built-in Rails server)

# Installing the Rails Application

```bash
sudo -s

# install bety
cd /usr/local
git clone https://github.com/PecanProject/bety.git

# install gems
cd bety
gem install bundler # not needed if you already have bundler
bundle install
exit
```

and configure BETY

```bash
INSTALLATION_DIRECTORY=/usr/local   # Rails developers in particular may want to change this.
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
