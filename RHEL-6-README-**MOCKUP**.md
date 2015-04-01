- [ ] Follow instructions [here](https://github.com/projectjellyfish/api/blob/master/INSTALL-RHEL.md)

--

## Create Jellyfish System User

Change to root (if not already):
````
su -
````

Add a jellyfish system user:

```shell
useradd jellyfish
```

Unlock jellyfish user by issuing the passwd command to assign a password:

```shell
passwd jellyfish
```

## Install Pre-Requisites

Change to root (if not already):
````
su - 
````

Then install pre-requisites:
```shell
yum install git
yum install gcc-c++ patch readline readline-devel zlib zlib-devel
yum install libyaml-devel libffi-devel openssl-devel make
yum install bzip2 autoconf automake libtool bison iconv-devel
yum install sqlite-devel
yum install postgresql-devel
```

## Setup PostgreqSQL

Change to root (if not already):
````
su -
````

Install postgres: 

```shell
yum install postgresql-server
```

Note you will most likely need to [specify](https://wiki.postgresql.org/wiki/YUM_Installation) version 9.4 of postgres at this step.

From [PostgreSQL Post-Install](http://www.postgresql.org/download/linux/redhat/) guide:

<table><tr><td><i>Due to policies for Red Hat family distributions, the PostgreSQL installation will not be enabled for automatic start or have the database initialized automatically. To make your database installation complete, you need to perform these two steps</i></td></tr></table>

So run the following lines:

```shell
service postgresql initdb
chkconfig postgresql on
```

Then start the posgresql service:

```shell
service postgresql start
```

## Create Jellyfish PostgreqSQL DB and User

Change to the postgres user:
````shell
su postgres
````

Connect to the database server :
````shell
psql
````

Add the jellyfish database user (set your password to something very secure):
````
postgres=# CREATE USER jellyfish WITH PASSWORD 'myPassword';
````

Create the jellyfish database:
````
postgres=# CREATE DATABASE jellyfish;
````

Grant the jellyfish user access to the jellyfish database:
````
postgres=# GRANT ALL PRIVILEGES ON DATABASE jellyfish to jellyfish;
````

Exit postgres:

````
postgres=# \q
````

## Install rbenv

Change to jellyfish system user (if not already):
````
su jellyfish
````

Then install rbenv as per the [rbenv install guide](https://github.com/sstephenson/rbenv), repeated below for convenience.

--

Check out rbenv into `~/.rbenv`:

```shell
git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
```

Add `~/.rbenv/bin` to your `$PATH` for access to the `rbenv` command-line utility:

```shell
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile

# Ubuntu Desktop note**: Modify your `~/.bashrc` instead of `~/.bash_profile`.

# Zsh note**: Modify your `~/.zshrc` file instead of `~/.bash_profile`.
```

Add `rbenv init` to your shell to enable shims and autocompletion:

```shell
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile

# _Same as in previous step, use `~/.bashrc` on Ubuntu, or `~/.zshrc` for Zsh._
``` 

Restart shell so PATH changes take effect and check if rbenv is setup:
```shell
source ~/.bash_profile 
type rbenv
#=> rbenv is a function
``` 

## Install ruby-build

Change to jellyfish system user (if not already):
````
su jellyfish
````

Install ruby-build as per the [ruby-build install guide](https://github.com/sstephenson/ruby-build), repeated below for convenience. 

--

Install ruby-build as an rbenv plugin, giving you access to the `rbenv install` command:

```shell
git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
```

This will install the latest development version of ruby-build into the `~/.rbenv/plugins/ruby-build` directory. From that directory, you can check out a specific release tag. To update ruby-build, run `git pull` to download the latest changes.

## Install Ruby and Set Global Version

Change to jellyfish system user (if not already):
````
su jellyfish
````

Install version of Ruby specified in [Jellyfish Gemfile](https://github.com/projectjellyfish/api/blob/master/Gemfile#L1):

````
rbenv install 2.2.1 # user ruby version number from jellyfish gemfile here
rbenv global 2.2.1  # user ruby version number from jellyfish gemfile here
````

## Install Bundler and Postgres Gem

Change to jellyfish system user (if not already):
````shell
su - jellyfish
````

Install [Bundler](https://github.com/bundler/bundler) and [PG](https://bitbucket.org/ged/ruby-pg/wiki/Home) gems:
````shell
gem install bundler
gem install pg
````

If `gem install pg` fails, then try again after running:
````
yum install postgresql-devel
````
According to [StackOverflow](http://stackoverflow.com/questions/23283999/gemextbuilderror-error-failed-to-build-gem-native-extension-centos-6-5), Postgresql development libraries may be required depending on the OS.

## Check out the latest code

````
cd /home/jellyfish
git clone https://github.com/projectjellyfish/api.git
````

## Install any gems needed

````
cd /home/jellyfish/api
bundle install
````

Running this may cause an error during install because of dependency issues regarding capybara-webkit.
Am investigating if [this ThoughtBot post](https://github.com/thoughtbot/capybara-webkit/wiki/Installing-Qt-and-compiling-capybara-webkit) contains a solution.

If `bundle install` fails, then try [again](http://www.programering.com/a/MjN4ITNwATY.html) after running the next few blocks (for CentOS 6.4):

Install qt dependencies:
```shell
yum install libX11-devel libXext-devel libXtst-devel
yum install libxcb libxcb-devel xcb-util xcb-util-devel
yum install flex bison gperf libicu-devel libxslt-devel ruby
yum install libXrender-devel
```

Then download a Qt source tarball, extract and run:
```shell
# Change qt version number appropriately
cd ~/Downloads
wget http://download.qt-project.org/official_releases/qt/4.8/4.8.6/qt-everywhere-opensource-src-4.8.6.tar.gz 

tar xzvf qt-everywhere-opensource-src-4.8.6.tar.gz
cd qt-everywhere-opensource-src-4.8.6
./configure -opensource -nomake examples -nomake tests
# type 'yes' when prompted during install
```

Run `gmake`, but be prepared - it takes around 6+ hours. Providing `-j` option makes your build faster:
```shell
gmake -j
```

Now run `gmake install` - this could take up to 30 minutes:
```shell
gmake install
```

Finally, create qt syslink:
```shell
ln -s /usr/local/Trolltech/Qt-4.8.6/bin/qmake /usr/bin/qmake
```

## Add this data to ./.env

You will need to create this file yourself (it is already in the .gitignore), the dotEnv gem uses this to to
"create" ENVIRONMENT variables.  Alternatively, you can simply create ENVIRONMENT vars yourself.

````
DATABASE_URL=postgres://jellyfish:myPassword@localhost:5432/jellyfish_production
CORS_ALLOW_ORIGIN=*
DEFAULT_URL=http://jellyfish-core-url.server.com
````

## Populate the database

Run the following rake commands.  You only need to run "rake sample:demo" if
you are wanting, sample data (useful for development).  Please note that this
rake task does not create the database or the database user (those will need
to be created based on the DB you are using)

````
rake db:setup
rake db:seed
rake sample:demo
````

If `rake db:setup` fails, then try editing `/var/lib/pgsql/data/pg_hba.conf` such that the auth method for all users is `md5`, _NOT_ `ident` and restarting the service. Derived from [here](http://stackoverflow.com/questions/13531527/getting-authentication-failed-error-with-postgresql-from-command-line) and [here](http://serverfault.com/questions/61128/configuring-the-pg-hba-conf-file-to-allow-access-from-other-servers-to-the-datab). Also, the PostgreSQL version should >= 9.4.

## Start the server (for development)

````
rails s
````