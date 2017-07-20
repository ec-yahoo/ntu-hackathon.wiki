This API allows client to get category information by categoryId.

### Table Name
`ecstore.category.get_category`

### Parameters
| Keys        | Description          | Required | Example               |
|-------------|----------------------|----------|-----------------------|
| categoryId | category id  | true     | `22152983414` |

### Sample Query
`select * from ecstore.category.get_category where categoryId ="22152983414"&format=json`

### Sample Response
```json
{
 "query": {
  "count": 1,
  "created": "2017-07-13T08:32:24Z",
  "lang": "en-US",
  "results": {
   "Response": {
    "Status": "ok",
    "Result": {
     "category": {
      "categoryId": "152983414",
      "name": "單眼相機/鏡頭",
      "level": 2,
      "isLink": 0,
      "isLeaf": 0,
      "isAdult": 0,
      "displayMode": "both",
      "parentCategoryId": "152983413"
     }
    }
   }
  }
 }
}
```