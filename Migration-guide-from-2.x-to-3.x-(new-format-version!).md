>  :warning: This page is a work in progress for the next version of Scenarioo which includes breaking changes

# Copy config file to documentation data directory

* Locate your Scenarioo configuration file and **make sure, that it has the name** `config.xml`.
 * If you configured the config directory in Tomcat's servlet context, it wilil be there (either `scenariooConfigurationDirectory` or `configurationDirectory`).
 * If not, it will be in a folder called `.scenarioo` in the home directory of the user, that is running the Tomcat server (e.g.: `/home/scenarioo/.scenarioo`)
 * With the new Scenarioo version, the file is **always expected to be named** `config.xml`.
* Copy `config.xml` to the documentation directory, which is defined as `testDocumentationDirPath`in the config file.
* Remove `testDocumentationDirPath`from the config.xml file.

# Tell Scenarioo where to find the data

* If you previously defined the path to the config file as a Tomcat servlet context parameter:
 * Rename that parameter to `scenariooDataDirectory`.
 * Set the value to the path that was previously defined in the config file as `testDocumentationDirPath`.
* If it is not defined in the servlet context, then you have two options now to set it:
 * Define it in the servlet context as described above or
 * define an environment variable called `SCENARIOO_DATA_DIR` and set the value there.
 * See also [[here|How-Scenarioo-knows-where-to-find-the-data-(new-format-version!)]] for the full list of rules about the data directory.