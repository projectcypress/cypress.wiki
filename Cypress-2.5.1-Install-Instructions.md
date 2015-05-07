**NOTICE: Cypress 2.5.1 requires a clean install of Cypress; it cannot be installed as an upgrade from 2.4.1 or below. It’s best to install Cypress 2.5.1 on a clean operating system, or to use one of the Cypress 2.5.1 VMs.** If you are installing on the same system that was used for Cypress <=2.4.1, the MongoDB database must be deleted before installing the new measure bundle. To delete the database, follow the “Deleting MongoDB” instructions [here](Cypress-Install-FAQs#deleting-mongodb).

**NOTICE: Cypress 2.5.1 DOES NOT support bundle versions older than 2.5.0. If you want to use the 2.4.0 measure bundle which includes the 2013 measures, use Cypress 2.4.1 found [here](https://github.com/projectcypress/cypress/wiki/Cypress-2.4.1-Install-Instructions)**

An instance of The Cypress v2.5 Certification tool can be started using either an Amazon Machine Image (AMI), a virtual machine (VM), or via Software Source Code.  The AMI and VM methods will allow you to easily start up an instance of the Cypress application.  All three installation processes are detailed below.

## Amazon Machine Image
An AMI is a virtual machine template that can be used to clone an instance of an Amazon Elastic Compute Cloud virtual machine.  Amazon Virtual machines can be run for a low cost hourly fee (see: http://aws.amazon.com/ec2/pricing/).  You can find instructions on starting up a Cypress V2 AMI at the following link:
<br><br>
http://projectcypress.org/documents/Cypress_AMI_Instructions.pdf

You will need an NLM VSAC account to download value set definitions and finalize the installation of the AMI.  You can sign up for an NLM VSAC account at https://uts.nlm.nih.gov/home.html. Click the Sign Up link in the upper right of the page

## Virtual Machine
A virtual machine (VM) is a software implementation of a computer that executes programs like a physical machine.  Cypress provides a 64bit VM image that contains a fully installed instance of the Cypress application.  This VM can be imported into a Virtual Machine infrastructure like VMWare or VirtualBox.  You can download the VM image as an Open Virtualization Format (OVF) file at the following link:
<br><br>
https://s3.amazonaws.com/cypress_public/Cypress_v2.5.1_Public_VM.tgz

Note that the VM is 64-bit and will need to be run on a 64-bit infrastructure.

Once you have started the Cypress VM instance you'll need to SSH into the machine image.  You can connect to the VM image using the following username and password:

     Username: ubuntu
     Password: CypressPwd

You will need an NLM VSAC account to download value set definitions and finalize the installation of the VM.  You can sign up for an NLM VSAC account at https://uts.nlm.nih.gov/home.html. Click the 'Sign Up' link in the upper right of the page.

Once connected to the VM you need to install the Stage 2 Meaningful Use value sets and measures.  This can be done by running the following command once logged in. When running the sudo command you will be prompted for the user password (CypressPwd).  When running the command to download and install the bundle you will be prompted for your NLM username and password.

   
    sudo su - cypress
    cd /home/cypress/cypress
    
    git checkout lib/tasks
    bundle update health-data-standards
    wget --http-user=<NLM_USER> --http-password=<NLM_PASSWORD> http://demo.projectcypress.org/bundles/bundle-2.5.0.zip
    bundle exec rake bundle:import["./bundles/bundle-2.5.0.zip",true,true,"*",true,false] RAILS_ENV=production



## Software Source Code

There are two options for installing Cypress v2.5 from source code.

The installation will require the installation of the following components
  1. Ubuntu (these instructions are for Ubuntu version 14.04 LTS)
  2. Configure Proxy Settings
  3. Git
  4. RVM and Ruby 2.1.2
  5. MongoDB
  6. Libxml2
  7. Nokogiri
  8. Cypress Source Code
  9. Measure definitions and value sets
  10. Configure Startup Processes
  11. Configure Passenger / Apache

1. Installing Ubuntu
-------------------------------------------

The ISO for ubuntu 14.04 LTS can be downloaded from the following URL:
http://releases.ubuntu.com/trusty/

These instructions were developed against the "64-bit PC (AMD64) server install CD" (ubuntu-14.04.1-server-amd64.iso).

Installing Ubuntu is a fairly straight-forward process, but for more details on installing Ubuntu please visit the following URLs:

**Graphical install using the desktop CD:**
https://help.ubuntu.com/community/GraphicalInstall

**Installation using the Alternate CD (more configuration options):**
https://help.ubuntu.com/14.04/installation-guide/index.html

Once Ubuntu has been installed you need to update the software on the computer using Apt.  Apt is a software package management system used by Ubuntu.  Note: the last command in the group below is only necessary if any packages were actually upgraded.

    sudo apt-get update
    sudo apt-get upgrade
    sudo shutdown -r now


At this point, you have a choice.  You can either continue following this written guide to manually install the Cypress application, or you can download a script that will install all of the required software components. To use the install script, follow instruction


A. Run Install Script
-------------------------------------------

The script is available at: https://raw.githubusercontent.com/projectcypress/cypress/v2.5.1/contrib/install_cypress.sh The script needs to be run as root, sudo ./install_cypress.sh will work. Passing a parameter of --help will display all the options the script supports. If you get a "permission denied" error while trying to run the installation script, you may need to set it as executable, using chmod +x ./install_cypress.sh.

    wget https://raw.githubusercontent.com/projectcypress/cypress/v2.5.1/contrib/install_cypress.sh
    chmod +x ./install_cypress.sh
    sudo ./install_cypress.sh

Also note that while running the installation script you may see a message when installing the mongdb database that it is incompatible. This is probably erroneous and can be verified after the script has completed by checking that mongo is up and running and is a version that is compatible with Cypress. To do this execute the following when the script has finished.

    mongo 

You should see the mongo db console start with a message similar to this:

    MongoDB shell version: 2.6.4

Please note that the shell version should be some version of 2.6.*. In order to exit the Mongo shell, type exit.

Import the measure bundle
-------------------------------------------

Cypress releases measure bundles that contain the measure artifacts that are needed to begin the certification process:  

In addition to the measure bundle, the value sets need to be loaded into Cypress from the NLM VSAC Service. _You will need an NLM account in order to complete this step and load value sets from the VSAC service._ Register for an account at:
https://uts.nlm.nih.gov/home.html

**Run the following command to download  and install the measure bundle**

    sudo su - cypress
    cd /home/cypress/cypress
    bundle update health-data-standards
    bundle exec rake cypress:bundle_download_and_install RAILS_ENV=production

You will be prompted for your NLM Username and Password to download the bundle.

B. Manual Install
-------------------------------------------
 
Now on with the manual install process. You will likely want to install an SSH server.  This will allow you to connect remotely to the machine.

    sudo apt-get install openssh-server

Once SSH is installed, you can determine the IP address of the machine using the command

    ifconfig

In the output of this command, look under the block labelled eth0, you should find an IP address after the label **inet addr:**.

2. Configure Proxy Settings
-------------------------------------------

This step is only required if the server you are installing Cypress onto needs to go through an HTTP proxy server to reach the internet.  These steps will ensure that the appropriate proxy settings are in place for every user that logs into the system.

Use your favourite text editor to create a file in _/etc/profile.d_ named **http_proxy.sh** with the following contents.  In the sample below, replace _your.proxy.host.com_ with the fully-qualified host name of your proxy server, and _your.proxy.port_ with the port number that the proxy server uses.

    # Set up system-wide HTTP proxy settings for all users
    http_proxy='http://your.proxy.host.com:your.proxy.port/'
    https_proxy='http://your.proxy.host.com:your.proxy.port/'
    export http_proxy https_proxy

Set proper permissions on the new file, and load the settings into the current environment.  NOTE: the proxy settings will automatically be loaded when a user logs in, but we are manually loading them here, to avoid having to log out and log back in again.

    sudo chmod 0644 /etc/profile.d/http_proxy.sh
    source /etc/profile.d/http_proxy.sh

Make sure that the _sudo_ command will allow the new proxy settings to be passed to commands it launches. This is done by using your text editor to create a file in _the /etc/sudoers.d_ directory named **http_proxy** (no extension) with the following contents:

    # keep http_proxy environment variables.
    Defaults env_keep += "http_proxy https_proxy"

Set proper permissions on the new file:

    sudo chmod 0440 /etc/sudoers.d/http_proxy

3. Installing Git
-------------------------------------------

Git is a source control system.  It will be used later to download the Cypress source code.

    sudo apt-get install git-core

4. Installing RVM and Ruby 2.1.2
-------------------------------------------

RVM is a system that allows managing different versions of Ruby.  It will allow the correct version of ruby to be easily installed on the system.  Ruby is the development language used for the Cypress application.

First we will need to install some dependencies:

    sudo apt-get install build-essential openssl libssl-dev libreadline6 libreadline6-dev curl zlib1g zlib1g-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt-dev autoconf libc6-dev ncurses-dev automake libtool bison subversion pkg-config

Next install RVM.  This will install RVM for all users

    curl -L get.rvm.io | sudo -i bash -s stable

Log out, and then log back in again so that the settings RVM installs will be loaded in your environment. Once you have logged back in, run the following commands. These will install some more dependencies.

We will install these dependencies using an admin console. The admin console can be opened with the following command:

    sudo -i

Next we want to set the autolibs flag in rvm
   
    rvm autolibs enable

Next we want to install Ruby 2.1.2 using RVM

    rvm install 2.1.2

If you get a message about installing dependencies, press 'q'.  We have already installed everything we will need.

Set ruby version 2.1.2 to be the default version:

    rvm --default 2.1.2

Finally install bundler.  Bundler is a Ruby Gem that allows downloading additional dependencies once we have the Cypress source code:

    gem install bundler -v '1.6.0'

Close the admin console by running:

    exit

setup rvm for the admin user:

    source /etc/profile.d/rvm.sh
    rvm use 2.1.2
    rvm --default 2.1.2

5. Installing MongoDB
-------------------------------------------

MongoDB is the database used by Cypress.  To install MongoDB run the commands:

    sudo sh -c "echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' >> /etc/apt/sources.list"
    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10
    sudo apt-get update
    sudo apt-get install -y mongodb-org

To test connection (wait at least 15 seconds to let the db start up), run the command below.  If the command exits with a error about not being able to connect, then reboot, and log back in as the admin user.  Sometimes mongodb fails to create a network socket when it is started immediately after installation.  It should automatically start when the system is rebooted.

    mongo

This should output 
**_MongoDB shell version: 2.6.x_**

Note that the version should read 2.6.0 or later.

Type 'exit' to exit the mongo shell

    exit

6. Installing libxml2 2.8 from source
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
    cd

7. Installing Nokogiri using libxml2 2.8
-------------------------------------------

Nokogiri is used by Cypress for XML processing and validation and must be installed against the libxml2 2.8
libraries that were installed in step 6.

    sudo -i
    gem install nokogiri -v '1.6.0' -- --with-xml2-dir=/usr/local/lib --with-xml2-include=/usr/local/include/libxml2
    exit

8. Cypress Source Code
-------------------------------------------

**add cypress user (only if you did not create the VM with a Cypress user, i.e., when using EC2)**

    sudo adduser cypress
    sudo usermod -G sudo cypress
    sudo usermod -G rvm cypress
    sudo su - cypress

**Getting the Cypress code**

    git clone https://github.com/projectcypress/cypress.git
    cd cypress
    git checkout v2.5.1 -b 2.5.1
    bundle install
    exit

9. Import the measure bundle
-------------------------------------------

Cypress releases measure bundles that contain the measure artifacts that are needed to begin the certification process:  

In addition to the measure bundle, the value sets need to be loaded into Cypress from the NLM VSAC Service. _You will need an NLM account in order to complete this step and load value sets from the VSAC service._ Register for an account at:
https://uts.nlm.nih.gov/home.html

**Run the following command to download  and install the measure bundle**

    sudo su - cypress
    cd /home/cypress/cypress
    bundle update health-data-standards
    bundle exec rake cypress:bundle_download_and_install RAILS_ENV=production

You will be prompted for your NLM Username and Password to download the bundle.

    
10. Configure Startup Processes
-------------------------------------------

Configure delayed job to start up on server startup.  At this point, you should still have a shell open as the cypress user:

    cd ~
    echo -e '#!/bin/bash\ncd /home/cypress/cypress\n. /usr/local/rvm/scripts/rvm\nbundle exec rake jobs:work RAILS_ENV=production\n' > start_delayed_job.sh
    chmod +x start_delayed_job.sh
    
    echo -e 'start on started mongodb\nstop on stopping mongodb\n\nscript\nexec sudo -u cypress /home/cypress/start_delayed_job.sh >> /tmp/delayed_worker.log 2>&1\nend script\n' > /tmp/delayed_worker.conf
    sudo mv /tmp/delayed_worker.conf /etc/init/delayed_worker.conf
    sudo start delayed_worker
    exit

11. Configure Passenger / Apache
-------------------------------------------

Install apache and passenger with the following commands:

    sudo -i
    apt-get install apache2=2.4.*
    gem install passenger -v '4.0.50'

These should be the dependencies required for passenger:

    apt-get install libcurl4-openssl-dev apache2-prefork-dev libapr1-dev libaprutil1-dev

Install the apache passenger module.  If you need other dependencies, the installer will tell you:

    passenger-install-apache2-module

The end of the passenger apache module install will tell you to edit two files.

The following set of commands will do those edits for you.  Update the site configuration with:

    cat << CYPRESS_SITE_END > /etc/apache2/sites-available/cypress
     <VirtualHost *:80>
       PassengerRuby /usr/local/rvm/wrappers/ruby-2.1.2/ruby
       DocumentRoot /home/cypress/cypress/public
       TimeOut 1200
       <Directory /home/cypress/cypress/public>
          AllowOverride all
          Options -MultiViews
          # comment out the next line if you're on Apache < 2.4
          Require all granted
       </Directory>
    </VirtualHost>
    CYPRESS_SITE_END

Make the default apache site be the cypress provided content:

    rm /etc/apache2/sites-enabled/000-default*
    ln -s ../sites-available/cypress /etc/apache2/sites-enabled/000-default.conf

Update the apache configuration with the following commands:

    cat << PASSENGER_CONF_END > /etc/apache2/mods-available/cypress.conf
    LoadModule passenger_module /usr/local/rvm/gems/ruby-2.1.2/gems/passenger-4.0.50/buildout/apache2/mod_passenger.so
    PassengerRoot /usr/local/rvm/gems/ruby-2.1.2/gems/passenger-4.0.50
    PassengerDefaultRuby /usr/local/rvm/wrappers/ruby-2.1.2/ruby
    PASSENGER_CONF_END
    ln -f -s /etc/apache2/mods-available/cypress.conf /etc/apache2/mods-enabled/cypress.conf

Restart apache:

    service apache2 restart

Exit the root shell:

    exit

To open the Cypress web app you'll need the server IP address from step 1.  The server IP address was found
from the ifconfig command.  Open a web browser and enter

    http://<server_ip_address>/

This should open the Cypress web application.  Click on the "Create New User" link to add a new user and to get started with Cypress