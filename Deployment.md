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


## On local machine.

 * add gems to Gemfile
```
## Gemfile:
  gem 'capistrano', '~> 3.17', require: false
  gem 'capistrano3-puma'
  gem 'capistrano-rails', '~> 1.4', require: false
  gem 'capistrano-rvm'
```
* install dependencies
```
  bundle install
  RAISL_ENV=staging cap staging install --trace
```
  * run a simple task to create a `shared` directory on target.


## On target machine:
  * In `shared` directory, move in shared files, like:
  ```
 'config/database.yml', 
 'config/credentials/staging.key', 
 'config/environments/staging.rb'
  ```


## On local machine:

* Create customized tasks, store it at `<project>/lib/tasks/`, Capistrano can load them.
```
  ## config/deploy.rb
  desc 'Install new ruby if ruby-version is required'
  task :rvm_install_ruby do
    on roles(:app) do
      execute("#{fetch(:rvm_installed)} install #{fetch(:rvm_ruby_version)} -C --with-jemalloc")
      execute("#{fetch(:rvm_installed)} use #{fetch(:rvm_ruby_version)}")
    end
  end
```