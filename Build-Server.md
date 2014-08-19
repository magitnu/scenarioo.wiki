### Jenkins

http://ci.scenarioo.org or http://build.scenarioo.org (both forward to http://54.88.202.24:8081)

### Demos

Latest release: http://demo.scenarioo.org/scenarioo-master

Development for future release: http://demo.scenarioo.org/scenarioo-develop

### Add a new branch to be built and deployed

* Click "New Item" in the Jenkins menu
* Set the name of the new build job to "scenarioo-<my-branch-name>"
* Select "Copy existing Item" and enter "scenarioo-master" as the base item.
* Click "Ok"
* Set the correct branch next to "Branches to build"
* In the post-build task where the "deploy-demo" task is called, set "BRANCH=<my-branch-name>".

It's important that you use exactly the same <my-branch-name> values for both occurrences. It does not have to be the exact git branch name, but it should identify the branch. Only use alphanumeric characters and the dash in <my-branch-name>. Otherwise you may run into problems.

### Maintenance of the build server

The server is maintained by adiherzog and forkch. Contact them if you need a Jenkins account.

### Setup of build server

There are a number of aliases defined in the .bash_aliases file of the ubuntu user. They all start with `sc-` and lead to the Tomcat, Jenkins and the Scenarioo data directories.

### Tomcat
**Periodic restart of tomcat**

Tomcat is regularly restarted at 6 o'clock in the morning via a cronjob.

Since tomcat sometimes hangs/crashes a smoketest jenkins job is setup which checks all 5 minutes the general availability of the demo site (develop and master). Another cronjob checks every 15 minutes if this smoketest failed and restarts tomcat accordingly.