### _These instructions are for the Cypress Validation Utility (CVU) v3, which is not the latest version of the CVU. CVU v4 is not yet available in downloadable form, but can be accessed for non-PHI testing at https://cypressvalidator.healthit.gov._

## Cypress Validation Utility Bundle Install

You will need an NLM VSAC account to download value set definitions and finalize the installation of the VM.  You can sign up for an NLM VSAC account at https://uts.nlm.nih.gov/home.html. Click the 'Sign Up' link in the upper right of the page.

Depending on the bundle version you wish to use, you will need to specify `bundle-2015` (for the 2015 measures) or `bundle-2016` (for the 2016 measures) for the version flag. Replace BUNDLE_VERSION in the command below with your chosen bundle.

**Run the following commands import the measure bundle**

    cd /opt/cypress-validation-utility
    /opt/ruby_build/builds/opt/cypress-validation-utility/bin/bundle exec rake bundle:download_and_install version=BUNDLE_VERSION RAILS_ENV=production