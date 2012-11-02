The installation will require the installation of the following components
  1. Ubuntu (these instructions are for Ubuntu version 1204 LTS)
  2. Git
  3. RVM and Ruby 1.9.3
  4. MongoDB
  5. Libxml2
  6. Nokogiri
  7. Cypress Source Code
  8. Measure definitions and value sets
  9. Configure Startup Processes
  10. Configure Passenger / Apache


  1. Installing Ubuntu
-------------------------------------------

The ISO for ubuntu 12.04 LTS can be downloaded from the following URL:
http://releases.ubuntu.com/precise/
  
These instructions were developed against the 64 bit Server install

Installing Ubuntu is a strait forward process, but for more details on installing Ubuntu please visit the following URLs:

**Graphical install using the desktop CD:**
https://help.ubuntu.com/community/GraphicalInstall

**Installation using the Alternate CD (more configuration options):**
https://help.ubuntu.com/12.04/installation-guide/index.html

Once Ubuntu has been installed you need to update the Apt packages.  Apt is a software package management system used by Ubuntu.

    sudo apt-get update

Next you will likely want to install an SSH server.  This will allow you to connect remotely to the machine.

    sudo apt-get install openssh-server
  
Once SSH is installed, you can determine the IP address of the machine using the command

    ifconfig
  
In the output of this command, look under the block labeled eth0, you should find an IP address under the label inet address.

2. Installing Git
-------------------------------------------

Git is a source control system.  It will be used later to download the Cypress source code.

    sudo apt-get install git-core

3. Installing RVM and Ruby 1.9.3
-------------------------------------------

RVM is a system that allows managing different versions of Ruby.  It will allow the correct version of ruby to be easily installed on the system.  Ruby is the development language used for the Cypress application.

First we will need to install some dependencies

    sudo apt-get install build-essential openssl libssl-dev libreadline6 libreadline6-dev curl git-core zlib1g zlib1g-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt-dev autoconf libc6-dev ncurses-dev automake libtool bison subversion pkg-config

Next install RVM.  This will install RVM for all users

    curl -L get.rvm.io | sudo bash -s stable

Once you have logged back in, run the following commands.  These will install some more dependencies.

We will install these dependencies using an admin console.  The admin console can be opened with the following command

    sudo bash
  
To install RVM and dependencies run the following commands

    source /etc/profile.d/rvm.sh
    rvm pkg install openssl

Next we want to install Ruby 1.9.3 using RVM

    rvm install 1.9.3 --with-openssl-dir=/usr/local/rvm/usr
  
If you get a message about installing dependencies, press 'q'.  We have already installed everything we will need.
  
Set ruby version 1.9.3 to be the default version

    rvm --default 1.9.3
  
Finally install bundler.  Bundler is a Ruby Gem that allows downloading additional dependencies once we have the Cypress source code

    gem install bundler
  
Close the admin console by running

    exit
  
setup rvm for the cypress user

    source /etc/profile.d/rvm.sh
    rvm use 1.9.3
    rvm --default 1.9.3

4. Installing MongoDB
-------------------------------------------

MongoDB is the database used by Cypress.  To install MongoDB run the commands:

    sudo sh -c "echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' >> /etc/apt/sources.list"
    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10
    sudo apt-get update
    sudo apt-get install mongodb-10gen
  
To test connection (wait at least 15 seconds to let the db start up), run the command:

    mongo

This should output 
**_MongoDB shell version: 2.2.0_**
  
Note that the version must read 2.2.0 or later

Type 'exit' to exit the mongo shell

    exit

5. Installing libxml2 2.8 from source
-------------------------------------------

Libxml2 version 2.8 must be installed for XML processing and validation.  It can be installed from source
using the following commands:

    cd /tmp
    wget ftp://xmlsoft.org/libxml2/libxml2-2.8.0.tar.gz
    tar xzf libxml2-2.8.0.tar.gz
    cd libxml2-2.8.0/
    ./configure 
    make
    sudo make install

6. Installing Nokogiri using libxml2 2.8
-------------------------------------------

Nokogiri is used by Cypress for XML processing and validation and must be installed against the libxml2 2.8
libraries that were installed in step 6.

    rvmsudo gem install nokogiri -- --with-xml2-dir=/usr/local/lib --with-xml2-include=/usr/local/include/libxml2

7. Cypress Source Code
-------------------------------------------

**add cypress user (only if you did not create the VM with a Cypress user, i.e., when using EC2)**

    sudo adduser cypress
    sudo usermod -G sudo cypress
    sudo su cypress
    source /etc/profile.d/rvm.sh

**Getting the Cypress code**

    cd /home/cypress
    git clone https://github.com/projectcypress/cypress.git
    cd cypress
    
    bundle install

8. Import the measure bundle
-------------------------------------------

Cypress releases measure bundles that contain the measure artifacts that are needed to begin the certification process

In addition to the measure bundle, the value sets need to be loaded into Cypress from the NLM VSAC Service.

**Run the following command to download the measure bundle**

    sudo su cypress
    cd /home/cypress/cypress
    source /etc/profile.d/rvm.sh
    curl -u NLM_USERNAME:NLM_PASSWORD http://ec2-23-20-203-25.compute-1.amazonaws.com/bundles/bundle-latest.zip -o bundle-latest.zip 
   
You will need an NLM account in order to load value sets from the VSAC service.  

Register for an account at:
https://uts.nlm.nih.gov/home.html
   
Once you have the bundle and the account you can run the following commands to load the bundle.  Note that the NLM username/password must be entered as part of the third command below

    cd /home/cypress/cypress
    bundle exec rake bundle:import[/home/cypress/bundle-latest.zip,true] RAILS_ENV=production
    bundle exec rake cypress:cache_valuesets[NLM_USERNAME,NLM_PASSWORD] RAILS_ENV=production

9. Configure Startup Processes
-------------------------------------------

Configure delayed job to start up on server startup

    echo -e '#!/bin/bash\ncd /home/cypress/cypress\n. /usr/local/rvm/scripts/rvm\nbundle exec rake jobs:work RAILS_ENV=production\n' > /tmp/start_delayed_job.sh
    chmod a+x /tmp/start_delayed_job.sh
    mv /tmp/start_delayed_job.sh /home/cypress/
    
    echo -e 'start on started mongodb\nstop on stopping mongodb\n\nscript\nexec sudo -u cypress /home/cypress/start_delayed_job.sh >> /tmp/delayed_worker.log 2>&1\nend script\n' > /tmp/delayed_worker.conf
    sudo mv /tmp/delayed_worker.conf /etc/init/delayed_worker.conf
    sudo start delayed_worker

10. Configure Passenger / Apache
-------------------------------------------

Install apache and passenger with the following commangds

    sudo apt-get install apache2
    rvmsudo gem install passenger
  
These should be the dependencies required for passenger.

    sudo apt-get install libcurl4-openssl-dev apache2-prefork-dev libapr1-dev libaprutil1-dev
  
Install the apache passenger module.  If you need other dependencies, the installer will tell you

    rvmsudo passenger-install-apache2-module

The end of the passenger apache module install will tell you to edit two files.

The following set of commands will do those edits for you.  Update the site configuration with:

    echo -e '<VirtualHost *:80>\n   DocumentRoot /home/cypress/cypress/public\n   <Directory /home/cypress/cypress/public>\n      AllowOverride all\n      Options -MultiViews\n   </Directory>\n</VirtualHost>\n' > /tmp/default
    sudo mv /tmp/default /etc/apache2/sites-available/default

Update the apache configuration with the following commands.  The version of passenger in these commands
may need to be updated if a newer version of passenger is installed in the future.

    sudo sh -c "echo 'LoadModule passenger_module /usr/local/rvm/gems/ruby-1.9.3-p286/gems/passenger-3.0.18/ext/apache2/mod_passenger.so' >> /etc/apache2/apache2.conf"
    sudo sh -c "echo 'PassengerRoot /usr/local/rvm/gems/ruby-1.9.3-p286/gems/passenger-3.0.18' >> /etc/apache2/apache2.conf"
    sudo sh -c "echo 'PassengerRuby /usr/local/rvm/wrappers/ruby-1.9.3-p286/ruby' >> /etc/apache2/apache2.conf"
  
Restart apache

    sudo /etc/init.d/apache2 restart

To open the Cypress web app you'll need the server IP address from step 1.  The server IP address was found
from the ifconfig command.  Open a web browser and enter

http://&lt;server_ip_address from step 1&gt;/

This should open the Cypress web application.  Click on the "Create New User" link to add a new user and to get started with Cypress
  