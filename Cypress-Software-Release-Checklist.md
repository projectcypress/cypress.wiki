# Prepare Supporting Gems
1. Merge Health Data Standards (HDS) and Quality Measure Engine (QME) packages down to master
1. Run all unit tests
1. Update version information
1. Tag with new version
1. Push to github
1. Release gems

# Prepare Cypress Source Code
1. Lead clinician verifies behavior of all CQMs and test patients against Cypress software
1. Merge Cypress down code from "develop" to "master"
1. Update HDS and QME version information to latest gems
1. Run bundle install to update all Ruby gems
1. Run all unit tests
1. Update version information
1. Tag with release version
1. Push to github

# Prepare Cypress VM
1. Create VM based off the published manual install instructions
1. Do not install bundle!!!
1. Save VM
1. Clone and launch VM 
1. Install bundle on the cloned VM
1. Run all unit tests
1. Walk through Application 
1. Export saved VM to OVF 
1. Import OVF 
1. Launch imported OVF
1. Install bundle in imported OVF VM
1. Run all unit tests
1. Run through application to verify QRDA Cat 1 test and QRDA Cat 3 test
1. Tar original OVF 
1. Push to S3
1. Independently verify that the VM is working with another engineer 

# Prepare Cypress AMI
1. Create AMI based off of install script
1. Do not install bundle
1. Save AMI as an image
1. Launch instance of image
1. Install bundle
1. Run all unit tests 
1. Run through application to verify QRDA Cat 1 test and QRDA Cat 3 test work
1. Independently verify that the AMI is working with another engineer 

# Prepare Demo Server
1. Clone demo server
1. Run upgrade instructions on cloned server
1. Run through application to verify QRDA Cat 1 test and QRDA Cat 3 test work

# Cypress Software Release Communications
1. Enumerate all Jira issues/features being addressed in this release
1. Introduce enumerated list of features and software defects, with links back to Jira on the release.html page that is part of the Cypress website
1. Once established, send link to this page to the announcement and talk lists, at least one week prior to a release of the Cypress software