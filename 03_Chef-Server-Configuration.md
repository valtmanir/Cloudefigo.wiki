[Chef](www.getchef.com) is a configuration automation tool very powerfull abilites of managing multiple servers.
In Cloudefigo we use Chef as configurtion manager for all servers. By installing Chef client on our cloud instances and assign a [run list](http://learn.chef.io/) we can automaticly configure instance configuration. More specificly we use Chef recipe that implements the encryption of the EBS volume attached to instance by setting the enviroment, packages and runs the encryption utlity.

###Chef server configuration: 
Chef deploys in various installation modes such as managed Chef (hosted) or standalone server. We have tested Cloudefig on a managed version only but same logic can apply to standalone chef with minor configuration changes.
Once you have logged to your Chef console make sure you configured you organization details in the administration tab. In order to configure recipts and management workstation you will need the validation.pem file and knife.rb file so download them to you management workstation. 
