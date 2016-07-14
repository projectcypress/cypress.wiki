**NOTICE: Cypress 3.0.0 is under active development. If you discover issues, please submit them to (https://github.com/projectcypress/cypress/issues). It only supports the updated 2015 Measure Bundle (bundle-2015-beta-20160623.zip) and the new 2016 Measure Bundle (bundle-2016-beta-20160623.zip)**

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

**Important:** The secret token for this application should be regenerated before using the VM or AWS image for safety. This can be done with the following commands:

    sudo su - cypress
    sed -i "s/[a-f0-9]\{32,128\}/$(cat /dev/urandom | env LC_CTYPE=c tr -dc 'a-e0-9' | fold -w 128 | head -n 1)/" /opt/cypress/config/secrets.yml
    sed -i "s/[a-f0-9]\{32,128\}/$(cat /dev/urandom | env LC_CTYPE=c tr -dc 'a-e0-9' | fold -w 128 | head -n 1)/" /opt/cypress-validation-utility/config/secrets.yml

Depending on the bundle version you wish to use, you will need to specify `2015-beta-20160707` (for the 2015 measures) `2016-beta-20160623` (for the 2016 measures) for the version flag. Replace BUNDLE_VERSION in the command below with your chosen bundle.

    sudo su - cypress
    cd /opt/cypress
    /opt/ruby_build/builds/opt/cypress/bin/bundle exec rake bundle:download_and_install version=BUNDLE_VERSION RAILS_ENV=production


If you also plan on using the Cypress Validation Utility, you will need to install the bundle for this as well. ** Skip this step if you are installing the 2016 measure bundle for the 2017 reporting year bundle. Cypress v3.0.0beta2 Validation Utility does not support the 2016 measure bundle. The final release will support both 2015 and 2016**

    cd /opt/cypress-validation-utility
    /opt/ruby_build/builds/opt/cypress-validation-utility/bin/bundle exec rake bundle:download_and_install version=BUNDLE_VERSION RAILS_ENV=production

## Software Source Code

The installation will require the installation of the following components
  1. Ubuntu (these instructions are for Ubuntu version 16.04 LTS)
  2. Configure Proxy Settings
  3. Installing Git
  4. MongoDB
  5. Cypress User
  6. Rbenv
  7. Cypress Source Code and Configuration
  8. Generate a secret token
  9. Measure definitions and value sets
  10. Configure Startup Processes
  11. Configure Unicorn and Nginx

1. Installing Ubuntu
-------------------------------------------

The ISO for ubuntu 16.04 LTS can be downloaded from the following URL:
http://releases.ubuntu.com/xenial/

These instructions were developed against the "64-bit PC (AMD64) server install CD" (ubuntu-16.04-server-amd64.iso).

Installing Ubuntu is a fairly straight-forward process, but for more details on installing Ubuntu please visit the following URLs:

**Graphical install using the desktop CD:**
https://help.ubuntu.com/community/GraphicalInstall

**Installation using the Alternate CD (more configuration options):**
https://help.ubuntu.com/16.04/installation-guide/index.html

Once Ubuntu has been installed you need to update the software on the computer using Apt.  Apt is a software package management system used by Ubuntu.  Note: the last command in the group below is only necessary if any packages were actually upgraded.

    sudo apt-get update
    sudo apt-get -y upgrade
    sudo reboot

You will likely want to install an SSH server.  This will allow you to connect remotely to the machine.

    sudo apt-get install -y openssh-server

Once SSH is installed, you can determine the IP address of the machine using the command

    ifconfig

In the output of this command, look under the block starting with an e, you should find an IP address after the label **inet addr:**.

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

    sudo apt-get install -y git-core


4. Installing MongoDB
-------------------------------------------

MongoDB is the database used by Cypress.  To install MongoDB run the commands:

    echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
    sudo apt-get update
    sudo apt-get install -y mongodb-org
    sudo wget https://raw.githubusercontent.com/projectcypress/cypress-recipe/master/files/default/mongod.service -O /etc/systemd/system/mongod.service
    sudo systemctl start mongod
    sudo systemctl enable mongod

To test connection (wait at least 15 seconds to let the db start up), run the command below.  If the command exits with a error about not being able to connect, then reboot, and log back in as the admin user.  Sometimes mongodb fails to create a network socket when it is started immediately after installation.  It should automatically start when the system is rebooted.

    mongo

This should output
**_MongoDB shell version: 3.0.x_**

Note that the version should read 3.0.9 or later.

Type 'exit' to exit the mongo shell

    exit

5. Create Cypress User
-------------------------------------------

Add the cypress user (only if you did not create the VM with a Cypress user, i.e., when using EC2)

    sudo adduser cypress
    sudo usermod -G sudo cypress
    sudo su - cypress

**All commands below this line should be run as the cypress user.**

6. Installing Rbenv
-------------------------------------------

Rbenv is a system that allows managing different versions of Ruby.  It will allow the correct version of ruby to be easily installed on the system.  Ruby is the development language used for the Cypress application.

First we will need to install some dependencies:

    sudo apt-get install -y build-essential libssl-dev libreadline-dev zlib1g-dev

Next we need to install rbenv and ruby-version

    git clone https://github.com/rbenv/rbenv.git ~/.rbenv
    git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
    echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
    echo 'eval "$(rbenv init -)"' >> ~/.bashrc
    exec $SHELL -l

7. Fetching and configuring Cypress Source Code
-----------------------------------------------

**Install the additional dependencies for the application**

    sudo apt-get -y install nodejs

**Getting the Cypress code**

    git clone https://github.com/projectcypress/cypress.git
    cd cypress
    git checkout v3.0.0beta2 -b 3.0.0

**Installing the version of ruby required for your cypress version**

    rbenv install

**Installing the bundler gem in order to install the cypress dependencies**

    gem install bundler -v '1.12.5'

**Installing the cypress dependencies**

    bundle install

8. Generate a Secret Token
-------------------------------------------

This secret token is used by the cypress application throughout. This generates a secret token and keeps it held in your environment for the rest of the setup.

    secret_key=`cat /dev/urandom | env LC_CTYPE=c tr -dc 'a-e0-9' | fold -w 128 | head -n 1`

9. Import the measure bundle
-------------------------------------------

Cypress releases measure bundles that contain the measure artifacts that are needed to begin the certification process:

In addition to the measure bundle, the value sets need to be loaded into Cypress from the NLM VSAC Service. _You will need an NLM account in order to complete this step and load value sets from the VSAC service._ Register for an account at:
https://uts.nlm.nih.gov/home.html

Once you have an NLM user account, go to https://demo.projectcypress.org/bundles. You will be prompted for your NLM credentials. Manually download the bundle called 'bundle-2015-alpha-20160623.zip'. Note the full path for the following steps:

At this point, you should still have a shell open as the cypress user.

Depending on the bundle version you wish to use, you will need to specify `2015-beta-20160707` (for the 2015 measures) `2016-beta-20160623` (for the 2016 measures) for the version flag. Replace BUNDLE_VERSION in the command below with your chose bundle.

**Run the following commands import the measure bundle**

    cd /home/cypress/cypress
    bundle exec rake bundle:download_and_install version=BUNDLE_VERSION RAILS_ENV=production  SECRET_KEY_BASE=$secret_key


10. Configure Startup Process
-------------------------------------------

Configure delayed job to start up on server startup.  At this point, you should still have a shell open as the cypress user.

This line sets up a "secret key" that's used to generate cookies. It's needed in a couple of places in the app: the delayed job worker (so the worker will run) and the Cypress user's .bashrc file (so that user can run Rake tasks, and so the environment variable gets into the application).

    secret_key=`cat /dev/urandom | env LC_CTYPE=c tr -dc 'a-e0-9' | fold -w 64 | head -n 1`

    cat << DELAYED_WORKER_END | sudo dd of=/etc/systemd/system/cypress_delayed_worker.service
      [Unit]
      Description=delayed_worker
      After=mongod.service
      Requires=mongod.service

      [Service]
      Type=forking
      User=cypress
      Environment="SECRET_KEY_BASE=${secret_key}" "RAILS_ENV=production"
      WorkingDirectory=/home/cypress/cypress
      ExecStart=/home/cypress/.rbenv/shims/ruby /home/cypress/cypress/bin/delayed_job start -n 2 --pid-dir=./tmp/delayed_pids
      ExecStop=/home/cypress/.rbenv/shims/ruby /home/cypress/cypress/bin/delayed_job stop -n 2 --pid-dir=./tmp/delayed_pids
      TimeoutSec=120

      [Install]
      WantedBy=multi-user.target
    DELAYED_WORKER_END

You will then need to start and enable the service:

    sudo systemctl enable cypress_delayed_worker
    sudo systemctl start cypress_delayed_worker

11. Configure Unicorn / Nginx
-------------------------------------------

The following commands will setup unicorn for you.

    cat << CYPRESS_SITE_END | sudo dd of=/etc/systemd/system/cypress.service
      [Unit]
      Description=cypress

      [Service]
      Environment="AUTO_APPROVE=true" "IGNORE_ROLES=true" "SECRET_KEY_BASE=${secret_key}" "ENABLE_DEBUG_FEATURES=true" "DEFAULT_ROLE=" "RAILS_ENV=production" "BUNDLE_GEMFILE=/home/cypress/cypress/Gemfile"
      ExecStart=/home/cypress/.rbenv/shims/ruby /home/cypress/.rbenv/shims/bundle exec /home/cypress/.rbenv/shims/ruby /home/cypress/.rbenv/shims/unicorn --port 8000 config.ru
      ExecReload=/bin/kill -HUP $MAINPID
      KillSignal=TERM
      User=cypress
      WorkingDirectory=/home/cypress/cypress
      Restart=on-failure

      [Install]
      WantedBy=multi-user.target
    CYPRESS_SITE_END

Install nginx with the following commands:

    sudo apt-get install -y nginx

You will then need to enable and start the service:

    sudo systemctl enable cypress
    sudo systemctl start cypress

The following set of commands will setup nginx for you.  Update the site configuration with:

    cat << CYPRESS_SITE_END | sudo dd of=/etc/nginx/sites-available/cypress
      upstream primary {
        server localhost:8000;
      }

      server {
        listen 80;
        server_name _;

        root /home/cypress/cypress/public;

        try_files $uri/index.html $uri @app;

        location @app {
          proxy_pass http://primary;
          proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
          proxy_set_header Host \$http_host;
          proxy_redirect off;
        }

        error_page 500 502 503 504 /500.html;
        client_max_body_size 4G;
        keepalive_timeout 10;
      }
    CYPRESS_SITE_END

Make the default apache site be the cypress provided content:

    sudo rm /etc/nginx/sites-enabled/default
    sudo ln -s /etc/nginx/sites-available/cypress /etc/nginx/sites-enabled/default

Restart apache:

    sudo systemctl restart nginx

To open the Cypress web app you'll need the server IP address from step 1.  The server IP address was found
from the ifconfig command.  Open a web browser and enter

    http://<server_ip_address>/

This should open the Cypress web application.  Click on the "Create New User" link to add a new user and to get started with Cypress.