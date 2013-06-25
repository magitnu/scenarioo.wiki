This page describes the domain model of our user scenario documentation.

# Domain Model Objects

The following picture shows our most basic domain model, which corresponds to the input model of the files delivered by the build system or by the ui tests as input to the ngUSD-webapplication-server.

![the domain model with most importan resource objects](ngUSD-domain-model.png)


## Builds: May be tagged using links in the filesystem
One important speciality to mention are the build directories:
Using simple links in the filesystem it should be possible to link a build under a different name.
This gives the users the possibility to give important builds a tag and make such builds available under a unique name (some useful examples: "current" for the latest build that was successful or just "latest" for the latest no matter whether it was successful or not)

Links on unix filesystem may simply be set using the following command:
> ln -sf <destination-dir> <link-name>


# RESTful services URLs

The following examples show the most important URLs for accessing our rest services. This demonstartes how these URLs are consistently structured in our application.

* Getting all branches:
[http://localhost:8080/ngusd/rest/branches](http://localhost:8080/ngusd/rest/branches)

* Getting usecases and scenarios of a specific build:
[http://localhost:8080/ngusd/rest/branches/{branchName}/builds/{buildName}/usecases/]

* Getting pages and steps of a use case scenario:
[http://localhost:8080/ngusd/rest/branches/{branchId}/builds/{buildName}/usecases/{usecaseName}/scenarios/{scenarioName}/pages/]

* Getting details for a specific page step:
[http://localhost:8080/ngusd/rest/branches/{branchId}/builds/{buildName}/usecases/{usecaseName}/scenarios/{scenarioName}/pages/{pageName}/{pageOccurenceInScenario}/steps/{stepIndex}]

* Getting details for a specific page step with matching the names in the URL when they changed by taking the most similar name:
[http://localhost:8080/ngusd/rest/branches/{branchId}/builds/{buildName}/usecases/{usecaseName}/scenarios/{scenarioName}/searchSimilar]

# URLs in client

URLs in the ngUSD client are structured as follows:

{applicationURL}/{viewName}/{viewParameters}[queryParameters]

where ...
* {applicationURL} = the base application where the angular application is accessible (locally this is typically localhost:9000)
* {viewName} = the name of the view, e.g. "useCase", "scenario", ...
* {viewParameters} = contains the path to the selected object to display, which consists of names or ids or indexes of the objects, some examples:
  * in use case view: /{useCaseName}/{scenarioName}
  * in step view: /{useCaseName}/{scenarioName}/pageName}/{indexOfOccurenceOfThisPageInScenario}/{stepIndex}
* [queryParameters] are optional query parmameters in the URL, the following things may be passed as query parameters:
  * branch = the name of the branch to browse in (by default "trunk" is selected, or whatever was last selected in the user session)
  * build = the name of the build to browse in (by default "current")

Some client URL examples:
 * localhost:9000/useCase/BrowsingShopItems
 * localhost:9000/step/BrowsingShopItems/buying_3_cds/basketOverviewPage/3/2<br/>this means that the user is the 3rd time on the basket overview page and doing the second interaction step
 * localhost:9000/scenario/BrowsingShopItems/buying_3_cds?branch=februar_release&build=v2.1.1<br/>
   This is a link to a specific build on a specific branch

# Webapplication configuration

The following things should be configurable (on the server):
* name of the build to select by default
* name of the trunk to select by default
