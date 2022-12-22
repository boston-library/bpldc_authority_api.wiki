# Requirements:

`Capistrano` is used for simplifying and automate deployment. https://github.com/capistrano/capistrano

* Capistrano gems, like `capistrano/migration`, `capistrano-rvm`, `capistrano-puma`, etc.
* SSH key, credentials, for SSH login 
* staging.key, to decrpyt paramters for ssh connection


# Steps:
(The commands needed to run the deployment)
## On target machine:
 *  create a new user that is only for deployment, copying in the ssh key ( `ssh-keygen -m PEM` from cap server)
```
sudo adduser --disabled-password deployer
sudo su - deployer
cat ~/.ssh/staging.pub
```
 * As the user needs permission to restart -nginx-, provide permission using `visudo`
```
deployer ALL=(ALL) NOPASSWD:ALL
```  
 >  Note, this user can only login with SSH key, NO password/login shell is granted.
	  
 * Install `rvm` for the new user:
```  
\curl -sSL https://get.rvm.io | bash

source ~/.rvm/bin/rvm
```