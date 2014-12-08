Make sure you have cloned out the scenarioo maven repository as `../mvn-repo` relative to your scenarioo-java directory (scenarioo-java has been extracted out of the scenarioo-repository in issue #150)

1. From your scenarioo-java directory `cd ../mvn-repo` 
2. Run `git pull` to fetch all changes in the maven repository
3. `cd ../scenarioo-java`
4. Set final version number in `build.gradle` and remove the `SNAPSHOT` tag (should already be done if you're on the master branch, for temporary SNAPSHOT releases directly from develop branches you should keep the snapshot tag and maybe only use a higher snaphot number like "SNAPSHOT2" such you can switch the server project to use this higher snapshot version)
5. run `gradle clean build publish`
6. `cd ../mvn-repo`
7. Commit and push new files and directories to repository with the the following commit message format
    
    new scenarioo-java version x.y.z
8. If not on master branch: Bump version in `build.gradle` to next patch release and add `SNAPSHOT` tag (used to mark that this API release is not a final version when published to the maven repository)

**Development release**
If your API is only for the current development branch, push a snapshot release to the maven repository.

# Extend C&#35; API

The pre-condition is, that you pulled the whole scenarioo-cs API branch from repository. Set the final version number in `AddemblyInfo.cs` or in the Scenarioo project properties equal to x.y.z. The build number will automatically set in build server. Your final `git push` will trigger the Continuous Integration build on AppVeyor and deploy all build artifacts to NuGet store where you can shortly get it from there. To verify the build status, please refer to https://github.com/scenarioo/scenarioo-cs.

The NuGet package is reachable by: https://www.nuget.org/packages/Scenarioo-cs/