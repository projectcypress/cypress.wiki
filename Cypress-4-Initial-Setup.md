## Cypress Bundle Install

You will need an NLM VSAC account to download value set definitions and finalize the installation of the VM.  You can sign up for an NLM VSAC account at https://uts.nlm.nih.gov/home.html. Click the 'Sign Up' link in the upper right of the page.

Bundles are now installed through the Cypress web interface:

1. Download your bundle of choice. You will be prompted for your NLM VSAC credentials before the download begins:

  * Cypress bundle for the 2019 Reporting/Performance period (eCQM value sets as of May 4, 2018) (2018.0.1): https://cypressdemo.healthit.gov/measure_bundles/bundle-2018.zip

2. Navigate to the IP address/URL of your Cypress install. This will vary based on your installation method.
3. Sign into the Cypress web application.
4. Select the "Bundles" tab and then the "Import Bundle" button.
5. In the file selector, select the bundle downloaded in Step 1, then click the "Import Bundle" button.
6. Cypress will download the bundle in the background. When it is done will be able to begin testing in Cypress.

### Don't see the admin button?

In order to grant a user account admin access, you will need access to the underlying server.

1. Once you have installed the Cypress application, you will need to SSH into the server. You can connect to the server using the following username and password:

     Username: ubuntu
     Password: CypressPwd

2. Navigate to the cypress application directory and grant the permissions using the follow command. Replace EMAIL with the email address of the Cypress user account.
  ```
  sudo su - cypress
  cd /opt/cypress
  cypress run rake cypress:add_admin[EMAIL] RAILS_ENV=production
  ```