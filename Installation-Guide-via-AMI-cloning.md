<p>These instructions will guide you through launching an AWS EC2 instance to run the Cypress Project. Since there are already existing configured instances in the cloud, we can just clone what already exists so we can skip all software installation steps and jump right to configuration.</p>

<h2>Clone the AMI Instance</h2>
* Go to the AWS dashboard.
* Select the EC2 and click Launch Instance:
  * Select Launch Classic Wizard and hit Continue.
  * Choose the Community AMIs tab and search for Cypress Project (the AMI ID is ami-20c11a49)
  * From here, mostly just choose all defaults. The only things to change are:
    * Instance Details - The Instance Type needs to be bigger than Micro. Large should be fine.
    * Instance Details - On the page for key/value pairs, add a name to the instance.
    * Create Key Pair - For SSHing, name and create a private key.
    * Security Group - Just use default and we'll modify it.


<h2>Create and Configure a Security Group</h2>
* Once the instance is launched, return to the EC2 tab on the AWS dashboard and go to Security Groups from the navigation on the left.
* Choose the default security group (or whatever group you selected while launching) and switch to the Inbound tab:
  * Delete all rules that exist (Unless you know what you're doing and specifically want those rules in place)
  * Create a Custom TCP rule with a port range of 22 and source of 0.0.0.0/0 to allow SSHing.
  * Create a Custom TCP rule with a port range of 80 and source of 0.0.0.0/0 to allow Apache to answer requests.


## Configure Cypress
* Connect to the instance via SSH:
  * First make sure you have the right permissions on the private key you made/chose while launching. You can do this with a _chmod -700_.
  * Find the IP address of your AMI by clicking on it from the Instances page on the dashboard and scrolling down to the Public DNS entry.
  * Connect as the ubuntu user - _ssh -i \<path to private key\> ubuntu@\<public DNS\>_
* Once you're connected to your instance, we'll need to do final configuration:
  * Import project data:
    <pre>
      export DB_NAME=cypress_production
      export RAILS_ENV=production
      cd /var/www/Cypress/measures
      git pull origin master
      bundle install
      bundle exec rake mongo:reload_bundle
      cd /var/www/Cypress/Cypress
      git pull origin master
      bundle install
      bundle exec rake mpl:initialize
      redis-server &
      QUEUE=* bundle exec rake resque:work &
    </pre>
  * Configure Apache:
    <pre>
      sudo emacs /etc/apache2/httpd.conf
      Change the ServerName entry to your own domain or at least the IP address of your instance.
      sudo /etc/init.d/apache2 restart
    </pre>