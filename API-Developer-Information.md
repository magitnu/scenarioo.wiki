# Task of an API

The APIs are used to store documentation information that can then be displayed by the Scenarioo web application. Therefore an API has to store information in the the format that Scenarioo can understand.

## File structure

See [File Structure](file-structure)

## File contents

The structure of the files is defined by the Java API. From the Java API we also create an [XML Schema](https://github.com/scenarioo/scenarioo-java/blob/develop/src/main/resources/scenarioo-schemas/scenarioo-api.xsd) that you can use as a reference. Unfortunately, this XML Schema does not have a proper namespace yet. Have a look at the following sections for more information about the XML files.

### Documentation root

* Configured in property `testDocumentationDirPath` of `config.xml` 
* Can also be set via `Manage` -> `General` -> `Documentation Data Directory Path` in the Scenarioo UI

This is the folder where all the Scenarioo documentation for one application resides. It's great if your API somehow allows to set the documentation root only once so that it does not have to be supplied each time a new use case, scenario or step is stored.

### Branch folder and branch.xml

Scenarioo allows to document several branches of your applications. You can use this to document coexisting branches and also to document different versions of your software. It most projects where we use Scenarioo so far, we document each version of our software as a separate branch.



Complex type `branch`.

# Concepts

[Labels](Labels)