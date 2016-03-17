>  :warning: This page is a work in progress for the next version of Scenarioo which includes breaking changes

* Locate your Scenarioo configuration file and make sure, that it has the name `config.xml`.
 * With the new Scenarioo version, the file is always expected to be named `config.xml`.
* Copy `config.xml`to the documentation directory, which is defined as `testDocumentationDirPath`in the config file.
* (Optional) Remove `testDocumentationDirPath`from the config.xml file.
* Overwrite the old path to the config file with the path to the documentation data.
 * If you defined the path as a Tomcat servlet context parameter (`scenariooConfigurationDirectory` or `configurationDirectory`), rename that parameter to `scenariooDataDirectory`.