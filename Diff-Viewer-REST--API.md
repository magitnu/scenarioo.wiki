#Diff Viewer REST API
## Parameter Overview
comparisonName

## API Calls
### Comparison Configuration
Returns the configuration of a comparison

Request URL:
>/diffViewer/comparisonConfiguration/comparisonName/:comparisonName

Request Method:
>GET

Example Request:
>http://localhost:8080/scenarioo/rest/diffViewer/comparisonConfiguration/comparisonName/exampleComparison

Example Response:
```json
{
   "baseBranchName":"gh-pages",
   "comparisonBranchName":"gh-pages",
   "comparisonBuildName":"2016-05-14T10:23:39.749",
   "name":"exampleComparison"
}
```

### BuildDiffInfos
Returns an array of BuildDiffInfo elements

Request URL:
>/diffViewer/baseBranchName/:baseBranchName/baseBuildName/:baseBuildName/buildDiffInfos

Request Method:
>GET

Example Request:
>http://localhost:8080/scenarioo/rest/diffViewer/baseBranchName/gh-pages/baseBuildName/2016-05-14T10:28:19.082/buildDiffInfos

Example Response:
```json
[
   {
      "added":0,
      "changed":0,
      "removed":0,
      "addedElements":[

      ],
      "removedElements":[

      ],
      "name":"compareToNew",
      "changeRate":0.0
   },
   {
      "added":0,
      "changed":2,
      "removed":0,
      "addedElements":[

      ],
      "removedElements":[

      ],
      "name":"exampleComparison",
      "changeRate":5.17420445
   },
   {
      "added":0,
      "changed":0,
      "removed":0,
      "addedElements":[

      ],
      "removedElements":[

      ],
      "name":"mostRecent",
      "changeRate":0.0
   }
]
```