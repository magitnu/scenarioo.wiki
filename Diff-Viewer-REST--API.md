#Diff Viewer REST API
## Parameter Overview
comparisonName

## API Calls
### Comparison Configuration
Returns the configuration of a comparison

Request URL:
`/diffViewer/comparisonConfiguration/comparisonName/:comparisonName`

Request Method:
`GET`

Example Request:
`http://localhost:8080/scenarioo/rest/diffViewer/comparisonConfiguration/comparisonName/exampleComparison`

Example Response:
```json
{
   "baseBranchName":"gh-pages",
   "comparisonBranchName":"gh-pages",
   "comparisonBuildName":"2016-05-14T10:23:39.749",
   "name":"exampleComparison"
}
```
