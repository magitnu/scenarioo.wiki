#Diff Viewer REST API
## Parameter Overview
| Parameter            | Description      | 
| :------------------- | :------------------------------------    |
| comparisonName       | Name of the active comparison       | 
| baseBranchName       | Name of the active branch      |
| baseBuildName        | Name of the active build      |
| useCaseName          | Name of the active use case      |
| scenarioName         | Name of the active scenairo      |
| stepIndex            | Index of the active step      |

Further information about these parameters can be found in the glossary:
https://github.com/magitnu/scenarioo/blob/develop/documentation/diff-viewer/glossary.md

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

### ScenarioDiffInfo
Returns a ScenarioDiffInfo element

Request URL:
>diffViewer/baseBranchName/:baseBranchName/baseBuildName/:baseBuildName/comparisonName/:comparisonName/useCaseName/:useCaseName/scenarioName/:scenarioName/scenarioDiffInfo

Request Method:
>GET

Example Request:
>http://localhost:8080/scenarioo/rest/diffViewer/baseBranchName/gh-pages/baseBuildName/2016-05-14T10:28:19.082/comparisonName/exampleComparison/useCaseName/OrderPizza/scenarioName/orderPizza_plusRedWine/scenarioDiffInfo

Example Response:
```json
{
   "added":0,
   "changed":1,
   "removed":2,
   "addedElements":[

   ],
   "removedElements":[
      {
         "stepLink":{
            "stepIdentifierForObjectRepository":"selectDrinks/0/1",
            "useCaseName":"OrderPizza",
            "pageIndex":3,
            "scenarioName":"orderPizza_plusRedWine",
            "pageName":"selectDrinks",
            "pageOccurrence":0,
            "stepInPageOccurrence":1,
            "stepIndex":5
         },
         "stepDescription":{
            "details":{

            },
            "labels":{
               "labels":[

               ],
               "empty":true
            },
            "screenshotFileName":"005.png",
            "index":5,
            "status":"success",
            "title":""
         }
      },
      {
         "stepLink":{
            "stepIdentifierForObjectRepository":"confirmation/0/0",
            "useCaseName":"OrderPizza",
            "pageIndex":5,
            "scenarioName":"orderPizza_plusRedWine",
            "pageName":"confirmation",
            "pageOccurrence":0,
            "stepInPageOccurrence":0,
            "stepIndex":7
         },
         "stepDescription":{
            "details":{

            },
            "labels":{
               "labels":[

               ],
               "empty":true
            },
            "screenshotFileName":"007.png",
            "index":7,
            "status":"success",
            "title":""
         }
      }
   ],
   "name":"orderPizza_plusRedWine",
   "changeRate":25.15692708
}
```

### ScenarioDiffInfos
Returns an array of ScenarioDiffInfo elements

Request URL:
>/diffViewer/baseBranchName/:baseBranchName/baseBuildName/:baseBuildName/comparisonName/:comparisonName/useCaseName/:useCaseName/scenarioDiffInfos

Request Method:
>GET

Example Request:
>http://localhost:8080/scenarioo/rest/diffViewer/baseBranchName/gh-pages/baseBuildName/2016-05-14T10:28:19.082/comparisonName/exampleComparison/useCaseName/OrderPizza/scenarioDiffInfos

Example Response:
```json
{
   "unknownPhoneNumber_asksToEnterAddress":{
      "added":0,
      "changed":0,
      "removed":0,
      "addedElements":[

      ],
      "removedElements":[

      ],
      "name":"unknownPhoneNumber_asksToEnterAddress",
      "changeRate":0.0
   },
   "orderPizza_plusRedWine":{
      "added":0,
      "changed":1,
      "removed":2,
      "addedElements":[

      ],
      "removedElements":[
         {
            "stepLink":{
               "stepIdentifierForObjectRepository":"selectDrinks/0/1",
               "useCaseName":"OrderPizza",
               "pageIndex":3,
               "scenarioName":"orderPizza_plusRedWine",
               "pageName":"selectDrinks",
               "pageOccurrence":0,
               "stepInPageOccurrence":1,
               "stepIndex":5
            },
            "stepDescription":{
               "details":{

               },
               "labels":{
                  "labels":[

                  ],
                  "empty":true
               },
               "screenshotFileName":"005.png",
               "index":5,
               "status":"success",
               "title":""
            }
         },
         {
            "stepLink":{
               "stepIdentifierForObjectRepository":"confirmation/0/0",
               "useCaseName":"OrderPizza",
               "pageIndex":5,
               "scenarioName":"orderPizza_plusRedWine",
               "pageName":"confirmation",
               "pageOccurrence":0,
               "stepInPageOccurrence":0,
               "stepIndex":7
            },
            "stepDescription":{
               "details":{

               },
               "labels":{
                  "labels":[

                  ],
                  "empty":true
               },
               "screenshotFileName":"007.png",
               "index":7,
               "status":"success",
               "title":""
            }
         }
      ],
      "name":"orderPizza_plusRedWine",
      "changeRate":25.15692708
   },
   "knownPhoneNumber_butIncorrectPhoneNumber":{
      "added":0,
      "changed":0,
      "removed":0,
      "addedElements":[

      ],
      "removedElements":[

      ],
      "name":"knownPhoneNumber_butIncorrectPhoneNumber",
      "changeRate":0.0
   }
}
```


==

### StepDiffInfo
Returns a StepDiffInfo element

Request URL:
>diffViewer/baseBranchName/:baseBranchName/baseBuildName/:baseBuildName/comparisonName/:comparisonName/useCaseName/:useCaseName/scenarioName/:scenarioName/stepIndex/:stepIndex/stepDiffInfo

Request Method:
>GET

Example Request:
>http://localhost:8080/scenarioo/rest/diffViewer/baseBranchName/gh-pages/baseBuildName/2016-05-14T10:28:19.082/comparisonName/exampleComparison/useCaseName/OrderPizza/scenarioName/orderPizza_plusRedWine/stepIndex/5/stepDiffInfo

Example Response:
```json
{
   "comparisonScreenshotName":"006.png",
   "pageName":"summary",
   "pageOccurrence":0,
   "stepInPageOccurrence":0,
   "index":5,
   "changeRate":1.25541664
}
```

### StepDiffInfos
Returns an array of StepDiffInfos elements

Request URL:
>/diffViewer/baseBranchName/:baseBranchName/baseBuildName/:baseBuildName/comparisonName/:comparisonName/useCaseName/:useCaseName/scenarioName/:scenarioName/stepDiffInfos

Request Method:
>GET

Example Request:
>http://localhost:8080/scenarioo/rest/diffViewer/baseBranchName/gh-pages/baseBuildName/2016-05-14T10:28:19.082/comparisonName/exampleComparison/useCaseName/OrderPizza/scenarioName/orderPizza_plusRedWine/stepDiffInfos

Example Response:
```json
{
   "0":{
      "pageName":"enterPhoneNumber",
      "pageOccurrence":0,
      "stepInPageOccurrence":0,
      "comparisonScreenshotName":"000.png",
      "index":0,
      "changeRate":0.0
   },
   "1":{
      "pageName":"confirmAddress",
      "pageOccurrence":0,
      "stepInPageOccurrence":0,
      "comparisonScreenshotName":"001.png",
      "index":1,
      "changeRate":0.0
   },
   "2":{
      "pageName":"selectPizza",
      "pageOccurrence":0,
      "stepInPageOccurrence":0,
      "comparisonScreenshotName":"002.png",
      "index":2,
      "changeRate":0.0
   },
   "3":{
      "pageName":"summary",
      "pageOccurrence":0,
      "stepInPageOccurrence":0,
      "comparisonScreenshotName":"003.png",
      "index":3,
      "changeRate":1.25541664
   }
}
```

### DiffScreenshot
Returns a screenshot with highlighted changes

Request URL:
>/diffViewer/baseBranchName/:baseBranchName/baseBuildName/:baseBuildName/comparisonName/:comparisonName/useCaseName/:useCaseName/scenarioName/:scenarioName/stepIndex/:stepIndex/stepDiffScreenshot

Request Method:
>GET

Example Request:
>http://localhost:8080/scenarioo/rest/diffViewer/baseBranchName/gh-pages/baseBuildName/last%20successful/comparisonName/exampleComparison/useCaseName/OrderPizza/scenarioName/orderPizza_plusRedWine/stepIndex/5/stepDiffScreenshot

Example Response:
![diffScreenshot](http://s33.postimg.org/duhfqsw8v/step_Diff_Screenshot.png)
