## Install Clean Version of Cypress v3.0.2

Follow the [Cypress V3.0.0 Install Instructions](https://github.com/projectcypress/cypress/wiki/Cypress-3.0-Install-Instructions) if you do not already have a running version of Cypress v3.0.0.

## Upgrade Existing Version of Cypress V3.0.0 or Cypress V3.0.1 to V3.0.2

Connect to your machine running cypress and run the following command:

    curl https://raw.githubusercontent.com/projectcypress/cypress/master/contrib/upgrade_cypress_300_to_latest.sh | sudo bash

**Note:** If the command seems hung, double check that it is not just waiting for your password. If you see `[sudo] password for username:` then type your password and hit enter and it will begin executing the updater.