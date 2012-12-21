An instance of The Cypress Certification tool can be started using either an Amazon Machine image or a virtual machine.  Both of these methods will allow you to easily start up an instance of the Cypress application.  

## Amazon Machine Image
An AMI is a virtual machine template that can be used to clone an instance of an Amazon Elastic Compute Cloud virtual machine.  Amazon Virtual machines can be run for a low cost hourly fee (see: http://aws.amazon.com/ec2/pricing/).  You can find instructions on starting up a Cypress V2 AMI at the following link:
<br><br>
http://projectcypress.org/documents/Cypress_AMI_Instructions.pdf

You will need an NLM VSAC account to download value set definitions and finalize the installation of the AMI.  You can sign up for an NLM VSAC account at https://uts.nlm.nih.gov/home.html. Click the Sign Up link in the upper right of the page

## Virtual Machine
A virtual machine (VM) is a software implementation of a computer that executes programs like a physical machine.  Cypress provides a VM image that contains a fully installed instance of the Cypress application.  This VM can be imported into a Virtual Machine infrastructure like VMWare or VirtualBox.  You can download the VM image as an Open Virtualization Format (OVF) file at the following link:

https://s3.amazonaws.com/Cypress_VM/Cypress_v2_Public_VM.tgz

Uncompress the above archive somewhere on your local system.  It will create a directory named *Cypress_v2_Public_VM*.  In that directory is a file named *Cypress_v2_Public.ovf*.  That file needs to be opened or imported into your virtualization utility of choice.

Once you have started the Cypress VM instance you'll need to SSH into the machine image.  You can connect to the VM image using the following username and password:

     Username: ubuntu
     Password: CypressPwd

You will need an NLM VSAC account to download value set definitions and finalize the installation of the VM.  You can sign up for an NLM VSAC account at https://uts.nlm.nih.gov/home.html. Click the Sign Up link in the upper right of the page

Once connected to the VM you need to install the Stage 2 Meaningful Use value sets and measures.  This can be done by running the following command once logged in.

    sudo /home/ubuntu/install_cypress.sh -­‐import -­‐nlm_user <user> -­‐nlm_passwd <pass>

The NLM username and password are those you registered with NLM.  Replace the <user> and <pass> sections above with your NLM username and password.  The password you are prompted for when you run the command is the VM password you logged in with (CypressPwd).  