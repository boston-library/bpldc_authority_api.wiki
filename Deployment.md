
***
`Capistrano` is used for simplifying and automate deployment. https://github.com/capistrano/capistrano

This project has been integrated with Jenkins for deployment. A couple of credentials have been embedded to Jenkins `Password Parameter`. They are then passed down and picked up by Capistrano. 
* SSH key, credentials, SSH user, etc.
* Branch that code is grabbed from.

***
`Capistrano` shares a couple of files between different releases. These files MUST be pre-presented at .<project>/shared/ directory on target server.
* database.yml, database connections
* staging.key, decrypt ssh connection parameters to `staging` server 



All deployment commands are already stored in a Jenkins job, like `ark_manager_deploy_dc3001_capistrano`, etc. Jenkins starts the deployment with providing parameters to `Build with Parameters`.


***
Capistrano regular deployment (ROLLBACK='NO') includes: 
* git checkout code
* install ruby according to .ruby-version 
* install bundler according to Gemfile.
* bundle install
* restart customized system services
* restart nginx.service

Most commands are from Capistrano gem. For example:
* `cap staging deploy --trace`
* `RAILS_ENV=production cap production deploy --dry-run`
* `cap staging deploy:rollback`
* `cap staging deploy:rollback ROLLBACK_RELEASE='20230215173309' --trace`

We can write our own tasks though. They will be put at <project>/lib/tasks/ directory. To make it simple, our tasks are in ./config/deploy.rb. 

---
Here is a sample of parameters provided to Jenkins:
* STAGE_NAME: staging
* BRANCH_NAME: master
* DEPLOY_USER: (password protected)
* SERVER_IP: (password protected)
* SSH_KEY: (password protected)
* ROLLBACK: yes
* ROLLBACK_TO_SPECIFIC_RELEASE: (20230209194118)

***

Capistrano can also rollback to previous deployment if necessary.  The `rollback` can be started by Jenkins by providing `yes` to `ROLLBACK` parameter. 'Rollback' to any previous release other very last one, providing "yes" to "ROLLBACK" and "release_number" to `ROLLBACK_TO_SPECIFIC_RELEASE`.

If "ROLLBACK" to previous release, provide "yes" (anything other than "NO") to "ROLLBACK". Jenkins run command `cap staging deploy:rollback`, as well as "systemctl restart nginx.service". Don't worry Jenkins job already has the command. 
If "ROLLBACK" to any other previous release, provide "yes" AND "release_number" to "ROLLBACK_TO_SPECIFIC_RELEASE". Then run it.

***
Reference:
* https://trac.bpl.org/Repository/ticket/1643
* https://trac.bpl.org/Repository/ticket/1690