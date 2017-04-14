## Set up apache

create config

`nano /etc/apache2/sites-available/new.conf`

```
<VirtualHost *:80>

	ServerName new.school332.ru

	ServerAdmin team@ifmo.su
	DocumentRoot /var/www/new

	ErrorLog ${APACHE_LOG_DIR}/error_new-school332.log
	CustomLog ${APACHE_LOG_DIR}/access_new-school332.log combined

	<Directory /var/www/new/>
                Options -Indexes
                AllowOverride All
                Order allow,deny
                allow from all
        </Directory>

</VirtualHost>
```

enable site

`a2ensite new.conf`

restart apache

`service apache2 reload`

## Create directory for site

root directory for site

`mkdir /var/www/new`

`cd /var/www/new`

## Git clone

`apt update`

install git

`apt install git`

clone codex-org project

`git clone https://github.com/codex-team/codex.edu ./`

## Install Composer

`curl -sS http://getcomposer.org/installer | php -- --filename=composer`

`chmod a+x composer sudo mv composer /usr/local/bin/composer`

## Install Codex Org

install dependences via Composer

`composer install`

copy and fill up .env

`cp .env.sample .env`

`nano .env`

```
# Set environment for kohana

#KOHANA_ENV = "DEVELOPMENT"
#KOHANA_ENV = "STAGING"
#KOHANA_ENV = "TESTING"
KOHANA_ENV = "PRODUCTION"

# Configurations
DOMAIN = "new.school332.ru"

# Set salts for hash functions
EMAIL_HASH_SALT = "**hereisyoursalt**"

##
# Redis prefix
##

REDIS_PREFIX = "new.school332:"
```

set up Telegram errors notifications

`cd config`

`cp telegram-notification.php.sample telegram-notification.php`

`nano telegram-notification.php`

…

`cd ../..`

copy htaccess

`cp tools/_.htaccess .htaccess`

// PHP Fatal error:  Call to a member function load() on null in
create cache and logs dirs

`cd application`

`mkdir cache logs`

`chmod 777 cache logs`

// error: PHP Fatal error:  Call to undefined function curl_init() in

`apt install php5-curl`

`service apache2 reload`

// Memcache PHP extention not loaded

`apt install memcached php5-memcached php5-memcache`

// mysql_connect(): The mysql extension is deprecated and will be removed in the future: use mysqli or PDO instead

`cd config`

`cp database.php.sample database.php`

`nano database.php`

…

## Create DB and user

```CREATE USER 'codex-org'@'%' IDENTIFIED BY '***';GRANT USAGE ON *.* TO 'codex-org'@'%' IDENTIFIED BY '***' WITH MAX_QUERIES_PER_HOUR 0 MAX_CONNECTIONS_PER_HOUR 0 MAX_UPDATES_PER_HOUR 0 MAX_USER_CONNECTIONS 0;CREATE DATABASE IF NOT EXISTS `codex-org`;GRANT ALL PRIVILEGES ON `codex-org`.* TO 'codex-org'@'%';```

MySQL

user: **dbuser**

pass: **dbpassword**

## Redis

install Redis

`apt install redis-server`

`apt install php5-redis`

`service apache2 reload`

copy config

`cp redis.php.sample redis.php`

## Set up emails

read comments inside this config file

`cp email.php.sample email.php`

# Set up social auth

`cp social.php.sample social.php`

## Create dirs for uploaded files

`mkdir branding pages users`

`chmod 777 branding pages users`

`cd pages`

`mkdir covers files images`

`chmod 777 covers files images`