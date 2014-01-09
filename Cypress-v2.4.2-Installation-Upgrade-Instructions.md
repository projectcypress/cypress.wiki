## Install Clean Version of Cypress v2.4.2

First follow the [Cypress 2.4.0 install instructions](https://github.com/projectcypress/cypress/wiki/Cypress-v2.4.0-Installation), then follow these detailed commands:

    git checkout Gemfile.lock
    git checkout lib/tasks
    git fetch origin
    git checkout -b 2.4.2 v2.4.2
    bundle install
    sudo service apache2 restart
    sudo stop delayed_worker
    sudo start delayed_worker

## Upgrade An Existing Version of Cypress v2.4.x to v2.4.2

Follow these detailed commands:

    sudo su - cypress
    cd /home/cypress/cypress
    rm -r tmp/cache/*    
    git fetch origin
    git checkout -b 2.4.2 v2.4.2
    bundle install
    sudo service apache2 restart
    sudo stop delayed_worker
    sudo start delayed_worker