## Install Clean Version of Cypress v6.1.2

Follow the [Cypress V6 Install Instructions](https://github.com/projectcypress/cypress/wiki/Cypress-6-Install-Instructions) if you do not already have a running version of Cypress v6.x.x.

## Upgrade Existing Version of Cypress V6.x.x to V6.1.2

Connect to your machine running cypress and run the following command:

    curl https://raw.githubusercontent.com/projectcypress/cypress/master/contrib/upgrade_cypress_60.sh | sudo bash -s -- -m

Note: If the upgrade appears to stall, try re-running running the upgrade script after running a command that requires you to enter your sudo credentials.