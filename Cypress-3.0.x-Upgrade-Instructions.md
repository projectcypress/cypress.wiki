## Install Clean Version of Cypress v3.0.3

Follow the [Cypress V3.0.0 Install Instructions](https://github.com/projectcypress/cypress/wiki/Cypress-3.0-Install-Instructions) if you do not already have a running version of Cypress v3.0.x.

## Upgrade Existing Version of Cypress V3.0.x to V3.0.3

Connect to your machine running cypress and run the following command:

    curl https://raw.githubusercontent.com/projectcypress/cypress/master/contrib/upgrade_cypress_30.sh | sudo bash

### Upgrade Caveats
* If the command seems hung, double check that it is not just waiting for your password. If you see `[sudo] password for username:` then type your password and hit enter and it will begin executing the updater.
* If you see the message `WARNING: Unable to merge cypress config cleanly, you will need to manually reset your settings in /opt/cypress/config/cypress.yml manually or through the admin control panel.`, please do not ignore it. This means the upgrade script had to reset the settings saved in cypress.yml due to a conflict between your settings and the settings file that is provided with cypress. In this case please take a look at the file located at the path provided and make sure the settings are correct for your environment. 
* If you are receiving Internal Server Errors after upgrading, please check to make sure your default bundle is set, as it may be unset by the issue listed above.