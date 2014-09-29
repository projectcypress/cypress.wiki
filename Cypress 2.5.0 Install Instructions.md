**NOTICE: Cypress 2.5.0 DOES NOT support bundle versions older than 2.5.0. If you want to use the 2.4.0 measure bundle which includes the 2013 measures, use Cypress 2.4.1 found [here](https://github.com/projectcypress/cypress/wiki/Cypress-2.4.1-Install-Instructions)**

An instance of The Cypress v2.5.0 Certification tool can be started using either an Amazon Machine Image (AMI), a virtual machine (VM), or via Software Source Code.  The AMI and VM methods will allow you to easily start up an instance of the Cypress application.  All three installation processes are detailed below.

## Amazon Machine Image
An AMI is a virtual machine template that can be used to clone an instance of an Amazon Elastic Compute Cloud virtual machine.  Amazon Virtual machines can be run for a low cost hourly fee (see: http://aws.amazon.com/ec2/pricing/).  You can find instructions on starting up a Cypress V2 AMI at the following link:
<br><br>
http://projectcypress.org/documents/Cypress_AMI_Instructions.pdf

You will need an NLM VSAC account to download value set definitions and finalize the installation of the AMI.  You can sign up for an NLM VSAC account at https://uts.nlm.nih.gov/home.html. Click the Sign Up link in the upper right of the page.

## Virtual Machine
A virtual machine (VM) is a software implementation of a computer that executes programs like a physical machine.  Cypress provides a 64bit VM image that contains a fully installed instance of the Cypress application.  This VM can be imported into a Virtual Machine infrastructure like VMWare or VirtualBox.  You can download the VM image as an Open Virtualization Format (OVF) file at the following link:
<br><br>
https://s3.amazonaws.com/cypress_public/Cypress_v2.5.0_Public_VM.tgz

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
    bundle exec rake cypress:bundle_download_and_install RAILS_ENV=production

## Software Source Code

1. Installing Ubuntu
-------------------------------------------

The ISO for Ubuntu 14.04 LTS can be downloaded from the following URL:
http://releases.ubuntu.com/trusty/

These instructions were developed against the "64-bit PC (AMD64) server install CD" (ubuntu-14.04.1-server-amd64.iso).

Installing Ubuntu is a fairly straight-forward process, but for more details on installing Ubuntu please visit the following URLs:

**Graphical install using the desktop CD:**
https://help.ubuntu.com/community/GraphicalInstall

**Installation using the Alternate CD (more configuration options):**
https://help.ubuntu.com/14.04/installation-guide/index.html

Once Ubuntu has been installed you need to update the Apt packages.  Apt is a software package management system used by Ubuntu. Note: the last command in the group below is only necessary if any packages were actually upgraded.

    sudo apt-get update
    sudo apt-get upgrade
    sudo shutdown -r now

2. Run Install Script
-------------------------------------------

The script is available at:
https://raw.github.com/projectcypress/cypress/master/contrib/install_cypress.sh
The script needs to be run as root, _sudo ./install_cypress.sh_ will work. Passing a parameter of **--help** will display all the options the script supports. If you get a "permission denied" error while trying to run the installation script, you may need to set it as executable, using `chmod +x ./install_cypress.sh`.

    wget https://raw.github.com/projectcypress/cypress/master/contrib/install_cypress.sh
    chmod +x ./install_cypress.sh
    sudo ./install_cypress.sh

Also note that while running the installation script you may see a message when installing the mongdb database that it is incompatible.  This is probably erroneous and can be verified after the script has completed by checking that mongo is up and running and is a version that is compatible with Cypress. To do this execute the following when the script has finished.
   
    mongo 

You should see the mongo db console start with a message similar to this: 

    MongoDB shell version: 2.6.4

Please note that the shell version should be some version of 2.6.*. In order to exit the Mongo shell, type `exit`.

3. Import the measure bundle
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

4. Run Cypress Web Application
-------------------------------------------

To open the Cypress web app you'll need the server IP address from step 1.  The server IP address can be found
with the ifconfig command.  Open a web browser and enter

http://&lt;server_ip_address&gt;/

This should open the Cypress web application.  Click on the "Create New User" link to add a new user and to get started with Cypress
