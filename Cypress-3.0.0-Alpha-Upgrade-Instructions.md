**NOTICE: Cypress 3.0.0 is under active development. If you discover issues, please submit them to (https://github.com/projectcypress/cypress/issues). It only supports the updated 2015 Measure Bundle (bundle-2015-alpha-20160512.zip)**

If you've already installed an earlier version of Cypress, the upgrade process is relatively simple. Use the following steps to update to the latest alpha build. Users upgrading from a version before alpha4 will require an extra step (listed below).

### Update the Cypress codebase
Connect to the Cypress server via a command line, and navigate to the directory where the Cypress code is located. For the Cypress-provided VMs/AMIs, the following will get you to the directory:

* `ssh ubuntu@<ip_of_server>`
* `sudo su - cypress` (note: will need to put in the password for the `ubuntu` user; by default this is `cypressPwd`)
* `cd cypress/`

Next, fetch the updated code from Cypress's GitHub repository, and check out the latest tagged release:

`git fetch`

`git checkout v3.0.0alpha5 -b 3.0.0alpha5`

### Update system and database
Next, you'll have to install updates to the RubyGems used by Cypress:

`bundle install`

### Update `Product` models PRE-ALPHA4 ONLY
If you're updating to a version before alpha4, the `Product` model needs to have a `Bundle` assigned to it, as we implemented multi-bundle support, for when we release more bundles. This can be accomplished by issuing the following commands in the `cypress` directory:

`rails console production`

`Product.update_all(:bundle => Bundle.all.first.id)`

### Restart the server
Lastly, restart the server, to ensure that all components update. This can be accomplished on the Cypress VM/AMI by issuing the following commands:

`exit` (gets you out of the `cypress` user)

`sudo shutdown -r now` (restarts the server)

Then, once the server has completed its restart, navigate to `http://<ip_of_server>` in your browser and ensure that the Cypress login page appears.
