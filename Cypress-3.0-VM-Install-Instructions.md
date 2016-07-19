A virtual machine (VM) is a software implementation of a computer that executes programs like a physical machine.  Cypress provides a 64bit VM image that contains a fully installed instance of the Cypress application.  This VM can be imported into a Virtual Machine infrastructure like VMWare or VirtualBox.  You can download the VM image as an Open Virtualization Format (OVF) file at the following link:
<br><br>
https://s3.amazonaws.com/cypress_public/Cypress_CVU.v3.0.0beta2_Public_VM.ova

Note that the VM is 64-bit and will need to be run on a 64-bit infrastructure and is compatible with VMWare Workstation 11 and 12, VMWare Player 7, VMWare Workstation Player 12, VMWare Fusion 6 - 8, and VirtualBox 5.1.x or higher.

If an error occurs stating that `The import failed because the ova did not pass OVF specification conformance or virtual hardware compliance checks.` then hit Retry. Once you hit Retry the VM will import successfully.

Once you have completed the install, proceed to [initial setup](https://github.com/projectcypress/cypress/wiki/Cypress-3.0-Initial-Setup).