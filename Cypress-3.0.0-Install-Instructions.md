**NOTICE: Cypress 3.0.0 is under active development. If you discover issues, please submit them to (https://github.com/projectcypress/cypress/issues). It only supports the updated 2015 Measure Bundle (bundle-2015-beta-20160707.zip) and the new 2016 Measure Bundle (bundle-2016-beta-20160623.zip)**

An instance of The Cypress v3 application can be started using either an Amazon Machine Image (AMI), a virtual machine (VM), or via Software Source Code.  The AMI and VM methods will allow you to easily start up an instance of the Cypress application.  All three installation processes are detailed below.

## Amazon Machine Image
An AMI is a virtual machine template that can be used to clone an instance of an Amazon Elastic Compute Cloud virtual machine.  Amazon Virtual machines can be run for a low cost hourly fee (see: http://aws.amazon.com/ec2/pricing/).  You can find instructions on starting up a Cypress V3 AMI at the following link:
<br><br>
http://projectcypress.org/documents/Cypress_AMI_Instructions.pdf

You will need an NLM VSAC account to download value set definitions and finalize the installation of the AMI.  You can sign up for an NLM VSAC account at https://uts.nlm.nih.gov/home.html. Click the Sign Up link in the upper right of the page

## Virtual Machine
A virtual machine (VM) is a software implementation of a computer that executes programs like a physical machine.  Cypress provides a 64bit VM image that contains a fully installed instance of the Cypress application.  This VM can be imported into a Virtual Machine infrastructure like VMWare or VirtualBox.  You can download the VM image as an Open Virtualization Format (OVF) file at the following link:
<br><br>
https://s3.amazonaws.com/cypress_public/Cypress_CVU.v3.0.0beta2_Public_VM.ova

Note that the VM is 64-bit and will need to be run on a 64-bit infrastructure and is compatible with VMWare Workstation 11 and 12, VMWare Player 7, VMWare Workstation Player 12, VMWare Fusion 6 - 8, and VirtualBox 5.1.x or higher.

If an error occurs stating that `The import failed because the ova did not pass OVF specification conformance or virtual hardware compliance checks.` then hit Retry. Once you hit Retry the VM will import successfully.

Once you have started the Cypress VM instance you'll need to SSH into the machine image.  You can connect to the VM image using the following username and password:

     Username: ubuntu
     Password: CypressPwd

You will need an NLM VSAC account to download value set definitions and finalize the installation of the VM.  You can sign up for an NLM VSAC account at https://uts.nlm.nih.gov/home.html. Click the 'Sign Up' link in the upper right of the page.

Once connected to the VM you need to install the Stage 2 Meaningful Use value sets and measures.  This can be done by running the following command once logged in. When running the sudo command you will be prompted for the user password (CypressPwd).  When running the command to download and install the bundle you will be prompted for your NLM username and password.


Depending on the bundle version you wish to use, you will need to specify `2015-beta-20160707` (for the 2015 measures) `2016-beta-20160623` (for the 2016 measures) for the version flag. Replace BUNDLE_VERSION in the command below with your chose bundle.

    sudo su - cypress
    cd /opt/cypress
    /opt/ruby_build/builds/opt/cypress/bin/bundle exec rake bundle:download_and_install version=BUNDLE_VERSION RAILS_ENV=production
    cd /opt/cypress-validation-utility
    /opt/ruby_build/builds/opt/cypress-validation-utility/bin/bundle exec rake bundle:download_and_install version=BUNDLE_VERSION RAILS_ENV=production


## Software Source Code

The installation will require the installation of the following components
  1. Ubuntu (these instructions are for Ubuntu version 14.04 LTS)
  2. Configure Proxy Settings
  3. Git
  4. RVM and Ruby 2.2.3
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

These instructions were developed against the "64-bit PC (AMD64) server install CD" (ubuntu-14.04.2-server-amd64.iso).

Installing Ubuntu is a fairly straight-forward process, but for more details on installing Ubuntu please visit the following URLs:

**Graphical install using the desktop CD:**
https://help.ubuntu.com/community/GraphicalInstall

**Installation using the Alternate CD (more configuration options):**
https://help.ubuntu.com/14.04/installation-guide/index.html

Once Ubuntu has been installed you need to update the software on the computer using Apt.  Apt is a software package management system used by Ubuntu.  Note: the last command in the group below is only necessary if any packages were actually upgraded.

    sudo apt-get update
    sudo apt-get upgrade
    sudo shutdown -r now


You will likely want to install an SSH server.  This will allow you to connect remotely to the machine.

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

4. Installing RVM and Ruby 2.2.5
-------------------------------------------

RVM is a system that allows managing different versions of Ruby.  It will allow the correct version of ruby to be easily installed on the system.  Ruby is the development language used for the Cypress application.

First we will need to install some dependencies:

    sudo apt-get install build-essential openssl libssl-dev libreadline6 libreadline6-dev curl zlib1g zlib1g-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt-dev autoconf libc6-dev ncurses-dev automake libtool bison subversion pkg-config

Next install RVM.  This will install RVM for all users

	gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3
    curl -sSL get.rvm.io | sudo bash -l -s stable

Source the RVM environment so we can use it here:

	source /usr/local/rvm/scripts/rvm	
	
Log out, and then log back in again so that the settings RVM installs will be loaded in your environment. Once you have logged back in, run the following commands. These will install some more dependencies.

We will install these dependencies using an admin console. The admin console can be opened with the following command:

    sudo -i


Next we want to set the autolibs flag in rvm
   
    rvm autolibs enable

Next we want to install Ruby 2.2.5 using RVM

    rvm install 2.2.5

If you get a message about installing dependencies, press 'q'.  We have already installed everything we will need.

Set ruby version 2.2.5 to be the default version:

    rvm --default 2.2.5

Finally install bundler.  Bundler is a Ruby Gem that allows downloading additional dependencies once we have the Cypress source code:

    gem install bundler -v '1.11.2'

Close the admin console by running:

    exit

setup rvm for the admin user:

    rvm use 2.2.5
    rvm --default 2.2.5

5. Installing MongoDB
-------------------------------------------

MongoDB is the database used by Cypress.  To install MongoDB run the commands:

    sudo sh -c "echo 'deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse' >> /etc/apt/sources.list"
    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10
    sudo apt-get update
    sudo apt-get install -y mongodb-org

To test connection (wait at least 15 seconds to let the db start up), run the command below.  If the command exits with a error about not being able to connect, then reboot, and log back in as the admin user.  Sometimes mongodb fails to create a network socket when it is started immediately after installation.  It should automatically start when the system is rebooted.

    mongo

This should output 
**_MongoDB shell version: 3.0.x_**

Note that the version should read 3.0.9 or later.

Type 'exit' to exit the mongo shell

    exit


6. Cypress Source Code
-------------------------------------------

**add cypress user (only if you did not create the VM with a Cypress user, i.e., when using EC2)**

    sudo adduser cypress
    sudo usermod -G sudo,rvm cypress
    sudo su - cypress

**Getting the Cypress code**

    git clone https://github.com/projectcypress/cypress.git
    cd cypress
    git checkout v3.0.0beta2 -b 3.0.0
    bundle install
    exit

7. Import the measure bundle
-------------------------------------------

Cypress releases measure bundles that contain the measure artifacts that are needed to begin the certification process:  

In addition to the measure bundle, the value sets need to be loaded into Cypress from the NLM VSAC Service. _You will need an NLM account in order to complete this step and load value sets from the VSAC service._ Register for an account at:
https://uts.nlm.nih.gov/home.html

Once you have an NLM user account, go to https://demo.projectcypress.org/bundles. You will be prompted for your NLM credentials. Manually download the bundle called 'bundle-2015-alpha-20160707.zip'. Note the full path for the following steps:

**Run the following commands import the measure bundle**

    sudo su - cypress
    cd /home/cypress/cypress
    bundle update health-data-standards
    bundle exec rake bundle:import['/path/to/bundle',true,true,'*',true,false] RAILS_ENV=production

Replace '/path/to/bundle' with the path of your downloaded bundle, keeping the quotation marks.
 
10. Configure Startup Processes
-------------------------------------------

Configure delayed job to start up on server startup.  At this point, you should still have a shell open as the cypress user.

This line sets up a Devise "secret key" that's used to generate cookies. It's needed in a couple of places in the app: the delayed job worker (so the worker will run) and the Cypress user's .bashrc file (so that user can run Rake tasks, and so the environment variable gets into the application).

    devise_key=`cat /dev/urandom | env LC_CTYPE=c tr -dc 'a-e0-9' | fold -w 64 | head -n 1`

    cd ~
    echo -e 'export DEVISE_SECRET_KEY=${devise_key}\n' >> ~/.bashrc
    echo -e '#!/bin/bash\ncd /home/cypress/cypress\n. /usr/local/rvm/scripts/rvm\nmkdir -p ./tmp/delayed_pids\nRAILS_ENV=production DEVISE_SECRET_KEY=${devise_key} ./bin/delayed_job start -n 3\n' > start_delayed_job.sh
    chmod +x start_delayed_job.sh
    
    echo -e 'start on started mongod\nstop on stopping mongod\n\nscript\nexec sudo -u cypress /home/cypress/start_delayed_job.sh >> /tmp/delayed_worker.log 2>&1\nend script\n' > /tmp/delayed_worker.conf
    sudo mv /tmp/delayed_worker.conf /etc/init/delayed_worker.conf
    sudo start delayed_worker
    exit

11. Configure Passenger / Apache
-------------------------------------------

Install apache and passenger with the following commands:

    sudo -i
    apt-get install apache2=2.4.*
    gem install passenger

These should be the dependencies required for passenger:

    apt-get install libcurl4-openssl-dev apache2-prefork-dev libapr1-dev libaprutil1-dev

Install the apache passenger module.  If you need other dependencies, the installer will tell you:

    passenger-install-apache2-module

The end of the passenger apache module install will tell you to edit two files.

The following set of commands will do those edits for you.  Update the site configuration with:

    cat << CYPRESS_SITE_END > /etc/apache2/sites-available/cypress
     <VirtualHost *:80>
       PassengerRuby /usr/local/rvm/wrappers/ruby-2.2.5/ruby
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

    cat << CYPRESS_MOD_END > /etc/apache2/conf-available/cypress
    SetEnv SECRET_KEY_BASE `cat /dev/urandom | env LC_CTYPE=c tr -dc 'a-e0-9' | fold -w 64 | head -n 1`
    CYPRESS_MOD_END
    SetEnv 
    ln -s /etc/apache2/conf-available/cypress /etc/apache2/conf-enabled/cypress.conf

    cat << PASSENGER_CONF_END > /etc/apache2/mods-available/cypress.conf
    LoadModule passenger_module /usr/local/rvm/gems/ruby-2.2.5/gems/passenger-4.0.50/buildout/apache2/mod_passenger.so
    PassengerRoot /usr/local/rvm/gems/ruby-2.2.5/gems/passenger-4.0.50
    PassengerDefaultRuby /usr/local/rvm/wrappers/ruby-2.2.5/ruby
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