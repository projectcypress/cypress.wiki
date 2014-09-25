**DEPRECATION WARNING: The install instructions have been deprecated, and may produce incorrect results. Please use a newer version of [Cypress](https://github.com/projectcypress/cypress/wiki), depending on which measure release you plan to use.**

## Install Clean Version of Cypress v2.4.1 

First follow the [Cypress 2.4.0 install instructions](https://github.com/projectcypress/cypress/wiki/Cypress-v2.4.0-Installation), then follow these detailed commands:

    git checkout Gemfile.lock
    git checkout lib/tasks
    git fetch origin
    git checkout -b 2.4.1 v2.4.1
    bundle install
    bundle update health-data-standards
    sudo service apache2 restart
    sudo stop delayed_worker
    sudo start delayed_worker

## Upgrade An Existing Version of Cypress v2.4.0 to v2.4.1

Follow these detailed commands:

    sudo su - cypress
    cd /home/cypress/cypress
    rm -r tmp/cache/*    
    git fetch origin
    git checkout -b 2.4.1 v2.4.1
    bundle install
    bundle update health-data-standards
    sudo service apache2 restart
    sudo stop delayed_worker
    sudo start delayed_worker