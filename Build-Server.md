# Jenkins

http://ci.scenarioo.org or http://build.scenarioo.org (both forward to http://54.88.202.24/jenkins)

# Demos

Latest release: http://54.88.202.24/scenarioo-master (or use shortcut http://demo.scenarioo.org)

Development for future release: http://54.88.202.24/scenarioo-develop

# Add a new branch to be built and deployed

* Click "New Item" in the Jenkins menu
* Set the name of the new build job to "scenarioo-<my-branch-name>"
* Select "Copy existing Item" and enter "scenarioo-master" as the base item.
* Click "Ok"
* Set the correct branch next to "Branches to build"
* In the post-build task where the "deploy-demo-and-run-e2e-tests" task is called, set "BRANCH=<my-branch-name>".

It's important that you use exactly the same <my-branch-name> values for both occurrences. It does not have to be the exact git branch name, but it should identify the branch. Only use alphanumeric characters and the dash in <my-branch-name>. Otherwise you may run into problems.

# Maintenance of the build server

The server is maintained by adiherzog and forkch. Contact them if you need a Jenkins account.

# Setup of build server

There are a number of aliases defined in the .bash_aliases file of the ubuntu user. They all start with `sc-` and lead to the Tomcat, Jenkins and the Scenarioo data directories.

# Demo Server

Demo is available at http://54.88.202.24/scenarioo-&lt;your-branch-name-here&gt;

## Restart tomcat manually

1. SSH to the demo server:
> ssh -i .ssh/Scenarioo-Keypair.pem ubuntu@54.88.202.24  

(you need the key for that! ask one of the Leads if you need it)

2. Stop and start tomcat:
> sudo service tomcat7 stop  
> sudo service tomcat7 start  

## Automatic Restart of Tomcat

this information is probably outdated, it seems that the restart does not realy work anymore ...

Tomcat is regularly restarted at 6 o'clock in the morning via a cronjob.

Since tomcat sometimes hangs / crashes a smoketest jenkins job is setup which checks all 5 minutes the general availability of the demo site (develop and master). Another cronjob checks every 15 minutes if this smoketest failed and restarts tomcat accordingly.

# Setup of e2e tests on build server

![End to End Tests Scenarioo Protractor](https://cloud.githubusercontent.com/assets/3780183/8078418/fe24f0b6-0f5d-11e5-87f2-1b738bc68d57.png)