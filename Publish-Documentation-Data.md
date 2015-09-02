Documentation can be published in two ways.

## Copy into documentation directory

Copy the data into the directory that is configured in `testDocumentationDirPath` in the `config.xml` file of your Scenarioo installation. Then call the `.../scenarioo/rest/builds/updateAndImport` endpoint to import the newly added build(s).

**Up to Version 2.0.1 of Scenarioo, this is the only possible way to publish data.**

## HTTP POST request

In future versions of Scenarioo **(probably starting from 2.1.0)** we will also allow adding new documentation data using a HTTP POST request.

For this to work, you need to define an API key in your `config.xml` file. This prevents people that do not have permission from adding documentation data. The API key has to be at least 30 characters long. Here's the relevant part from `config.xml`:

```
</configuration>
  ...
  <secretConfig>
    <apiKey>af98dfdaf4061a70247af775cdff3e72</apiKey>
  </secretConfig>
</configuration>
```

Use e.g. `curl` to add a documentation build to Scenarioo. Here's an example:

```
curl -v -F"file=@build-for-post.zip" http://localhost:8080/scenarioo/rest/builds?apiKey=af98dfdaf4061a70247af775cdff3e72

```

Please make sure you obey the following rules:

* The ZIP file must contain exactly one branch directory with a `branch.xml` file. The `branch.xml` file is only used if the branch did not exist yet in the documentation directory.
* The branch directory must contain exactly one build directory.
* The POST-Request must have the Content-Type `multipart/form-data`. If you use the above `curl` command, this works out of the box.
* The Multipart content must contain exactly one part that is of type `application/octet-stream`. This is the ZIP file. If you use the above `curl` command, this works out of the box.