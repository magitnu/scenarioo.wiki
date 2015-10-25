## Release Java library

Make sure you have cloned out the scenarioo maven repository as `../mvn-repo` relative to your scenarioo-java directory (scenarioo-java has been extracted out of the scenarioo-repository in issue #150)

1. From your scenarioo-java directory `cd ../mvn-repo` 
2. Run `git pull` to fetch all changes in the maven repository
3. `cd ../scenarioo-java`
4. Set final version number in `build.gradle` to a version that is not present in mvn-repo yet 
    * for productive releases from master branch: do not use the `SNAPSHOT` tag in version number (this should already be done if you're on the master branch, otherwise remove and commit it)
    * if not on master branch: Bump version in `build.gradle` to next patch release and add `SNAPSHOT` tag (used to mark that this API release is not a final version when published to the maven repository)
5. commit your changes (the new version number)
5. run `./gradlew clean build publish`
6. `cd ../mvn-repo`
7. Commit and push new files and directories to repository with the the following commit message format    
    new scenarioo-java version x.y.z
8. Change the version used in the webapplication (repository 'scenarioo' on appropriate branch) to use the newer version and commit.

## Release C&#35; library

The pre-condition is, that you pulled the whole scenarioo-cs repository. Set the final version number in `AddemblyInfo.cs` or in the Scenarioo project properties equal to x.y.z. The build number will automatically set in build server. Your final `git push` will trigger the Continuous Integration build on AppVeyor and deploy all build artifacts to NuGet store where you can shortly get it from there. To verify the build status, please refer to https://github.com/scenarioo/scenarioo-cs.

The NuGet package is reachable by: https://www.nuget.org/packages/Scenarioo-cs/