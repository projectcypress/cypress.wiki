## Deleting MongoDB
To delete the Cypress database from MongoDB, follow the following instructions. 

To start the MongoDB console, type:

    mongo

You should see text similar to:

    MongoDB shell version: 2.6.4
    connecting to: test
    >

From there, to show the databases on the system, type:
    
    show dbs

You should see something like:

    cypress_production 0.95GB

If you see the cypress_production database, type the following command to drop it from the system (**This will delete all of your Cypress 2.4 data**):
    
    use cypress_production
    db.dropDatabase()

The database is now gone, and the 2.5.0 measure bundle can be installed cleanly.

## Cypress 2.5.1 Patch Installation Instructions

change to Cypress user/Cypress directory:

    sudo su - cypress
    cd ~/cypress

Download the latest code from Git:

    git pull origin master
    git checkout v2.5.1 -b 2.5.1

Install new dependency:

    bundle update quality-measure-engine

Logout of Cypress user, and restart Cypress:
    
    logout
    sudo service apache2 restart
    sudo stop delayed_worker
    sudo start delayed_worker

Delete/recreate any affected tests.