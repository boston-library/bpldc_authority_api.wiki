# Requirements:

`Capistrano` is used for simplifying and automate deployment. https://github.com/capistrano/capistrano

* Capistrano gems, like `capistrano/migration`, `capistrano-rvm`, `capistrano-puma`, etc.
* SSH key, credentials, for SSH login 
* staging.key, to decrpyt paramters for ssh connection


# Steps:
## On target machine - where project being deployed to:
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


## On Capistrano server - where cap commands sent from.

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
EXPECTED_RUBY=`cat .ruby-version`
rvm reinstall "$EXPECTED_RUBY" -C --with-jemalloc
rvm use "$EXPECTED_RUBY"
gem install bundler:2.3.26
bundle install
cap install
```
* Update deployment file: `Capfile`, `config/deploy.rb`, `config/deploy/staging.rb`
```
RAISL_ENV=staging cap staging install --trace
```
  * run a deploy task to generate a `shared` directory on target.
```
RAISL_ENV=staging cap staging deploy:check --trace
```


## On target machine:
  * In `shared` directory, move in shared files, like:
  ```
 'config/database.yml', 
 'config/credentials/staging.key', 
 'config/environments/staging.rb'
  ```


## On Capistrano server:

* Create customized tasks, store it at `<project>/lib/tasks/`, Capistrano can load them.
> Here keep it simple, those tasks are stored in `config/deploy.rb`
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


* And these scripts are configuring with 'before' or 'after', that indicates which task should run first, which one comes next.
```
	## config/deploy.rb.
	## When we assign `before` or `after` to task, Capistrano knows which task should run before/after some other task. 
	## For following example, when Capistrano meet the "bundle:install" task, it knows that there is "boston_library:gem_update" must be run `immediate` before it. So it runs "boston_libary:gem_update" first, then run `bundler:install` 
   	before :'bundler:install', :'boston_library:gem_update'
	after :'deploy:cleanup', :'boston_library:restart_bpldc_puma'
```

* For multiple servers, SSH connections are configured in each different server, 
```
 server fetch(:server_ip).to_s, {
  :user => fetch(:user).to_s,
  :role => %w(app db web),
  :ssh_options => {
    :keys => fetch(:ssh_key).to_s
  }
 }
``` 

## On target machine:
* Although `puma` is installed with "bundle install", its wrapper needs to be running as following:
```
## /etc/systemd/system/bpldc_puma.service
....
ExecStart=/home/deployer/.rvm/bin/rvm 3.0.5 do /home/deployer/bpldc_authority_api/current/bin/puma -C /home/deployer/bpldc_authority_api/current/config/puma.rb
....
```

# References:
 
* https://trac.bpl.org/Repository/ticket/1643
* https://trac.bpl.org/Repository/ticket/1690