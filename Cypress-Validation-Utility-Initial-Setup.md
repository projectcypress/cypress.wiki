## Cypress Validation Utility Bundle Install

You will need an NLM VSAC account to download value set definitions and finalize the installation of the VM.  You can sign up for an NLM VSAC account at https://uts.nlm.nih.gov/home.html. Click the 'Sign Up' link in the upper right of the page.

**Note:** If you have both Cypress and the Cypress Validation Utility installed then you will not need to do this step as the two share a database.

Depending on the bundle version you wish to use, you will need to specify `2015-beta-20160707` (for the 2015 measures) or `2016-beta-20160623` (for the 2016 measures) for the version flag. Replace BUNDLE_VERSION in the command below with your chosen bundle.

**Run the following commands import the measure bundle**

    cd /opt/cypress-validation-utility
    /opt/ruby_build/builds/opt/cypress-validation-utility/bin/bundle exec bundle:download_and_install version=BUNDLE_VERSION RAILS_ENV=production