## Install Instructions

If you are installing Cypress from scratch, first follow the [Cypress 2.4.0 install instructions](https://github.com/projectcypress/cypress/wiki/Cypress-v2.4.0-Installation). Once you have completed the installation of 2.4.0, skip to the Patch Instructions below.

## Upgrade Instructions

If you are upgrading an existing Cypress 2.4.0 system you will need to run these commands, followed by the Patch Instructions:

    sudo su - cypress
    cd /home/cypress/cypress
    rm -rf tmp/cache/*

## Patch Instructions

    git fetch origin
    git checkout -b 2.4.1 v2.4.1
    bundle install
    sudo service apache2 restart
    sudo stop delayed_worker
    sudo start delayed_worker