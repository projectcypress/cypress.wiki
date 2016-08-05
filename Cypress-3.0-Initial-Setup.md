## Cypress Bundle Install

You will need an NLM VSAC account to download value set definitions and finalize the installation of the VM.  You can sign up for an NLM VSAC account at https://uts.nlm.nih.gov/home.html. Click the 'Sign Up' link in the upper right of the page.

Bundles are now installed through the Cypress web interface:

1. Download your bundle of choice. You will be prompted for your NLM VSAC credentials before the download begins:

  * 2015 Annual Update: https://cypressdemo.healthit.gov/measure_bundles/bundle-2015.zip
  * 2016 Annual Update: https://cypressdemo.healthit.gov/measure_bundles/bundle-2016.zip

2. Navigate to the IP address/URL of your Cypress install. This will vary based on your installation method.
3. Sign into the Cypress web application.
4. In the navigation bar at the top of the page, click the "Admin" button. If you don't see this button, you do not have sufficient privileges to install bundles. Skip to the section below to upgrade your account privileges, then resume the bundle install process.
5. Select the "Bundles" tab and then the "Import Bundle" button.
6. In the file selector, select the bundle downloaded in Step 1, then click the "Import Bundle" button.
7. Cypress will download the bundle in the background. When it is done will be able to begin testing in Cypress.

These steps can be repeated for multiple bundles.

##Optional Steps

### Don't see the admin button?

In order to grant a user account admin access, you will need access to the underlying server.

1. Once you have installed the Cypress application, you will need to SSH into the server. You can connect to the server using the following username and password:

     Username: ubuntu
     Password: CypressPwd

2. Navigate to the cypress application directory and grant the permissions using the follow command. Replace EMAIL with the email address of the Cypress user account.
  ```
  sudo su - cypress
  cd /opt/cypress
  /opt/ruby_build/builds/opt/cypress/bin/bundle exec rake cypress:add_admin[EMAIL] RAILS_ENV=production
  ```

  **NOTE:** If you followed the custom install instructions then the commands must instead be as follows (where your secret key is still loaded into the `$secret_key` environment variable):

  ```
  cd /home/cypress/cypress
  bundle exec rake cypress:add_admin[EMAIL] RAILS_ENV=production SECRET_KEY_BASE=$secret_key
  ```
3. Confirm the user can now view the "Admin" button in the navigation bar at the top of the page.

### Need TLS/SSL?

If you are deploying Cypress to a publicly available server, it is recommended you use TLS/SSL encryption to protect user data. The Cypress VMs and AMIs use NGINx to proxy requests to the Cypress tool and CVU (if installed). Instructions on how to enable SSL can be found at <https://www.digicert.com/ssl-certificate-installation-nginx.htm>.

