## Why do I need an API?

The APIs are used to store documentation information that can then be displayed by the Scenarioo web application. Therefore an API has to store information in the the format that Scenarioo can understand.

There are already APIs for a few languages, currently Java, C# and Java Script with WebDriverJS. If you use any other language / framework, you need to create an API for it. Please contact us, if you plan to write such a new API any other language. It would be great if you could open source it for the benefit of the Scenarioo community.

## File structure

Scenarioo documentation data is stored in a certain structure of folders and files. The image below illustrates this. The folder structure reflects the domain model (see [Core Concepts](Core-Concepts)) of Scenarioo.

[![](https://cloud.githubusercontent.com/assets/5416988/3470916/a2e181bc-02be-11e4-99af-aaa42c222128.jpg)](https://cloud.githubusercontent.com/assets/5416988/3470838/f6fab378-02bd-11e4-8405-06d4d89c90a3.jpg)

## File contents

The structure of the files is defined by the Java API. From the Java API we also create an [XML Schema](https://github.com/scenarioo/scenarioo-java/blob/develop/src/main/resources/scenarioo-schemas/scenarioo-api.xsd) that you can use as a reference. Unfortunately, this XML Schema does not have a proper namespace yet. Have a look at the following sections for more information about the XML files.

There's also an [example documentation](https://github.com/scenarioo/scenarioo/tree/develop/scenarioo-docu-generation-example/src/test/resources/example/documentation/scenarioDocuExample) build that you can use as a reference (produced by the Java API).

**Important note:** Whenever we talk about URL encoding here, we use the `+` sign to encode a space character instead of `%20`.

### Documentation Root

This is the folder where all the Scenarioo documentation for one application resides. It's great if your API somehow allows to set the documentation root only once so that it does not have to be supplied each time a new use case, scenario or step is stored.

* Configured in property `testDocumentationDirPath` of `config.xml` 
* Can also be set via `Manage` -> `General` -> `Documentation Data Directory Path` in the Scenarioo UI

### Branch Folder and branch.xml

Scenarioo allows to document several branches of your applications. You can use this to document coexisting branches and also to document different versions of your software. It most projects where we use Scenarioo so far, we document each version of our software as a separate branch. Usually this corresponds to a branch in our version control system.

* The documentation root has a sub folder for each branch
* In each branch folder, there needs to be a `branch.xml` file (complex type `branch` in XML schema)
* The folder name is the URL encoded version of the `name` value in the `branch.xml` 
* Mandatory fields:
  * name: Use something that identifies your branch or your software version, e.g. "Release 2014-10-25", "Version 3.1", "trunk" or "123-some-super-new-feature".

### Build Folder and build.xml

You probably want to run a regular build for generating the documentation data. For this purpose, each branch is structured in a number of builds.

* A branch folder has a sub folder for each build
* In each build folder, there needs to be a `build.xml` file (complex type `build` in XML schema)
* The folder name is the URL encoded version of the `name` value in the `build.xml` file
* Mandatory fields:
  * name: Use something that reflects the order of your builds, e.g. the date or a sequence number.
  * date: Start date / time of the build
* Important optional fields:
  * status: Whether the build was a `success` or `failed`. If the status is left empty, scenarioo will calculate it from the states of contained use cases and their scenarios. Scenarioo by default (if not configured otherwise) only supports "failed" and "success" as known status values.

### Use Case Folder and usecase.xml

The documentation is structured into use cases. These use cases should whenever possible reflect the business view. Typical examples are "log in", "send in-app message", "order pizza" or "change profile settings".

* A build folder has a sub folder for each use case
* In each use case folder, there needs to be a `usecase.xml` file (complex type `useCase` in XML schema)
* The folder name is the URL encoded version of the `name` value in the `usecase.xml` file
* Mandatory fields:
  * name: Use case name, e.g. "log in" or "change profile settings". Keep this short and use the description field for more information.
* Recommended fields:
  * status: Whether the use case was "success" or "failed". If not set explicitly scenarioo will calculate it later from all contained scenarios (it will assume "success" if all scenarios were a "success")
  * description: This should give a short description of the use case from a business perspective. All the use case descriptions together should give a good high level overview of the functionality your software offers.
  * labels: Add some info that is interesting on the use case level. E.g. you could label all use cases with "admin" that can only be performed with the admin role.


### Scenario Folder and scenario.xml

A scenario documents a certain path that is possible to perform a use case. For the "log in" use case this could be "successful log in", "failed because of wrong password", "use forgot password link", etc.

* A use case folder has a sub folder for each scenario
* In each scenario folder there needs to be a `scenario.xml` file (complex type `scenario` in XML schema)
* The folder name is the URL encoded version of the `name` value in the `scenario.xml` file
* Mandatory fields:
  * name: Scenario name, e.g. "successful log in"
  * status: Whether the scenario was successful. A scenario usually corresponds to one test case. Therefore this just says whether the test case was green. Scenarioo by default (if not configured otherwise) only supports "failed" and "success" as known status values.
* Recommended fields:
  * description: Here you can add further information about what's special in a scenario and add further documentation about the logic used in the scenario. E.g. "A successful login is only possible if the account is already activated.".
  * labels: Make navigation of scenarios easier, e.g. by labeling scenarios as "happy path" or "rare path".

### Steps

A scenario is made up of steps. Your API can either automatically produce steps on certain events or it can leave it up to the user to decide when a step should be created.

* A scenario folder contains the `steps` and the `screenshots` subfolder
* For each step, there is an image in the screenshot folder and an XML file in the steps folder (complex type `step` in XML schema)
* Screenshots can be any web image format (preferably png or jpeg, whichever better fits your application)
* The step XML files are just numbered like 000.xml, 001.xml, etc.
* Mandatory fields: none
* Recommended fields:
  * page (complex type): The page is there to group several steps of the same page. Therefore something like the jsp name or an html filename including the AngularJs route could be a good page name.
  * html (complex type): Source code of the page that was displayed in the moment the step was created. Leave it empty if your app is not HTML based.
  * metadata.details (complex type): Add any interesting stuff in this generic data structure. E.g. it can be used for adding information about backend calls that were made to build the page.

## Common Concepts

Here are some concepts that are used in various objects of the API file format.

* [Labels](Labels)
* [Details](Details)
* [Safe Identifiers](Safe Identifiers)