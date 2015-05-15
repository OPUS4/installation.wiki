# WIP: How to Set Up Development Environment

> **Note!** This is just a proposal!

> **WIP**: This setup has not been tested finally yet.

## Some Presumptions

* This tutorial presumes to have non-privileged user **jdoe** in Ubuntu to be set up.

## Install Ubuntu

Basic installation of Ubuntu 14.04 LTS isn't covered in detail here for there are many existing tutorials on this. Basically this tutorial has been tested with [Server edition of Ubuntu](http://www.ubuntu.com/server). On installing Ubuntu a non-privileged user called **jdoe** should be created. Of course, the user might get any different username, but then you need to adopt all occurrences of **jdoe** in this tutorial accordingly.

## Install All Software Requirements

After installation open console e.g. by connecting over SSH logging in as **jdoe**. Execute this command:

```bash
sudo apt-get install -V git mysql-server apache2 php5-cli libapache2-mod-php5 php-pear php5-mysql php5-curl php5-dev php5-gd php5-mcrypt php5-mysql php5-xsl php-log openjdk-7-jdk subversion
```

## Clone Repositories

### Forking

You probably want to create forks of repositories on github.com first for cloning those afterwards. Fork these repositories:

* https://github.com/opus4/application
* https://github.com/opus4/framework
* https://github.com/opus4/installation
* https://github.com/opus4/search

This tutorial presumes GitHub user **johndoe** having forked and renamed those repositories now being available under:

* https://github.com/johndoe/opus4-application
* https://github.com/johndoe/opus4-framework
* https://github.com/johndoe/opus4-installation
* https://github.com/johndoe/opus4-search

### Cloning

In your Ubuntu installation run these commands as user **jdoe**:

```bash
mkdir ~/repos
cd ~/repos
git clone https://github.com/johndoe/opus4-application application
git clone https://github.com/johndoe/opus4-framework framework
git clone https://github.com/johndoe/opus4-installation installation
git clone https://github.com/johndoe/opus4-search search
```

## Simulating Release

The following script is creating live compilation similar to Opus4 release tarballs from files in cloned repositories. It's been written to file **/home/jdoe/setup-opus4-dev.sh**.

```bash
#!/bin/bash

REPOS=/home/jdoe/repos
BASE=/var/local/opus4

mkdir -p "$BASE/"{install,libs,opus4,releases,solrconfig,testdata}
mkdir -p "$BASE/"testdata/{fulltexts,sql}

link()
{
        mount | awk -F '( on )| ' '{print $2}' | grep -x "$2" &>/dev/null || {
                mount --bind "$1" "$2"
        }
}

link "$REPOS/installation/"                         "$BASE/"install
link "$REPOS/application/"                          "$BASE/"opus4

mkdir -p "$BASE/"opus4/db/schema
mkdir -p "$BASE/"opus4/library/Opus

mkdir -p "$BASE/"opus4/application/configs/security
mkdir -p "$BASE/"opus4/modules/admin/views/scripts/enrichmentkey
mkdir -p "$BASE/"opus4/scripts/migration/{log,tmp}
mkdir -p "$BASE/"opus4/public/series_logos

mkdir -p "$BASE/"opus4/workspace/{export,incoming}

link "$REPOS/framework/db/schema/"                  "$BASE/"opus4/db/schema
link "$REPOS/framework/library/Opus/"               "$BASE/"opus4/library/Opus

[ -L "$BASE/"opus4/library/Apache ] || \
        ln -s ../../libs/SolrPhpClient/Apache       "$BASE/"opus4/library/Apache
[ -L "$BASE/"opus4/library/jpgraph ] || \
        ln -s ../../libs/jpgraph/src                "$BASE/"opus4/library/jpgraph
[ -L "$BASE/"opus4/library/Zend ] || \
        ln -s ../../libs/ZendFramework/library/Zend "$BASE/"opus4/library/Zend

link "$REPOS/search/"                               "$BASE/"solrconfig
#link "$REPOS/currently.missing/tests/fulltexts/"    "$BASE/"testdata/fulltexts
#link "$REPOS/currently.missing/tests/sql/"          "$BASE/"testdata/sql


find "$BASE/"opus4/workspace/ | xargs chmod a+w

[ -L "$BASE/"workspace ] || \
        ln -s opus4/workspace                          "$BASE/"workspace
```

Make it executable by running:

```bash
chmod 0755 /home/jdoe/setup-opus4-dev.sh
```

This script must be re-run on every system startup. Using upstart task is one option for achieving this. Write following content to file **/etc/init/setup-opus4-dev.conf** *(requiring root access)*.

```
description "Compiling Opus4 release"
start on filesystem
task
exec /home/soletan/setup-opus4-dev.sh
```

Run this script manually _this time_:

```bash
sudo start setup-opus4-dev
```

## Configure Web Server

```bash
sudo nano /etc/apache2/apache2.conf
```

This is opening text editor for fixing missing or commented-out rule `ServerName`. You should set it to something eligible or use `localhost` or `example.local` for testing purposes:

```
ServerName localhost
```

Next enable Apache modules supporting URL rewriting and PHP5:

```bash
sudo a2enmod rewrite php5
```

Now link provided Apache configuration for enabling web access on Opus4:

```bash
sudo -s /var/local/opus4/opus4/apacheconf/opus4-2.4 /etc/apache2/sites-available/opus4.conf
sudo a2ensite opus4
```

Try restarting Apache2:

```bash
sudo service apache2 restart
```

## Integrating Test Data

> **TODO** Include test data with any existing repository or find a way for integrating it separately.

## Running Opus4 Installer

Installer of Opus4 may be invoked now.

```bash
cd /var/local/opus4/install
sudo ./install.sh ubuntu
```
