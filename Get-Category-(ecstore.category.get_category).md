
API endpoint : ecstore.category.get_category


uri : http://partner.yql.yahoo.com:4080/v1/public/yql?q=select%20*%20from%20ecstore.category.get_category%20where%20categoryId%3D%22152983414%22&format=json


desc: get category by categoryId


required key: string of categoryId

responde : 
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