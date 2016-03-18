>  :warning: This page is a work in progress for the next version of Scenarioo which includes breaking changes

This page describes the rules of how Scenarioo determines in which directory it finds the documentation and configuration data.

Scenarioo searches for the data directory in the following order:

* It checks, if there is a Tomcat servlet context parameter called `scenariooDataDirectory`.
* Then it checks, if there is an environment variable called `SCENARIOO_DATA_DIR`.
* Otherwise it assumes that the data must lie in the default directory `.scenarioo` which is located in the home directory of the user, that is running the Tomcat server (e.g.: `/home/scenarioo/.scenarioo`).

