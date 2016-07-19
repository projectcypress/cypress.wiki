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

    sudo su - cypress
    cd /opt/cypress-validation-utility
    /opt/ruby_build/builds/opt/cypress-validation-utility/bin/bundle exec rake bundle:download_and_install version=BUNDLE_VERSION RAILS_ENV=production
