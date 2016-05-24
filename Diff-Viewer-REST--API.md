#Diff Viewer REST API
## Parameter Overview
comparisonName
baseBranchName
baseBuildName

## API Calls
### ComparisonConfiguration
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
   }
]
```

### BuildDiffInfo
Returns a BuildDiffInfo element

Request URL:
>/diffViewer/baseBranchName/:baseBranchName/baseBuildName/:baseBuildName/comparisonName/:comparisonName/buildDiffInfo

Request Method:
>GET

Example Request:
>http://localhost:8080/scenarioo/rest/diffViewer/baseBranchName/gh-pages/baseBuildName/2016-05-14T10:28:19.082/comparisonName/exampleComparison/buildDiffInfo

Example Response:
```json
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
}
```

### UseCaseDiffInfo
Returns a UseCaseDiffInfo element

Request URL:
>diffViewer/baseBranchName/:baseBranchName/baseBuildName/:baseBuildName/comparisonName/:comparisonName/useCaseName/:useCaseName/useCaseDiffInfo

Request Method:
>GET

Example Request:
>http://localhost:8080/scenarioo/rest/diffViewer/baseBranchName/gh-pages/baseBuildName/2016-05-14T10:28:19.082/comparisonName/exampleComparison/useCaseName/OrderPizza/useCaseDiffInfo

Example Response:
```json
{
   "added":0,
   "changed":1,
   "removed":0,
   "addedElements":[

   ],
   "removedElements":[

   ],
   "name":"OrderPizza",
   "changeRate":8.38564236
}
```

### UseCaseDiffInfos
Returns an array of UseCaseDiffInfo elements

Request URL:
>diffViewer/baseBranchName/:baseBranchName/baseBuildName/:baseBuildName/comparisonName/:comparisonName/useCaseDiffInfos

Request Method:
>GET

Example Request:
>http://localhost:8080/scenarioo/rest/diffViewer/baseBranchName/gh-pages/baseBuildName/2016-05-14T10:28:19.082/comparisonName/exampleComparison/useCaseName/OrderPizza/useCaseDiffInfo

Example Response:
```json
{
   "LookUpPhoneNumber":{
      "added":0,
      "changed":1,
      "removed":0,
      "addedElements":[

      ],
      "removedElements":[

      ],
      "name":"LookUpPhoneNumber",
      "changeRate":1.96276654
   },
   "OrderPizza":{
      "added":0,
      "changed":1,
      "removed":0,
      "addedElements":[

      ],
      "removedElements":[

      ],
      "name":"OrderPizza",
      "changeRate":8.38564236
   }
}
```