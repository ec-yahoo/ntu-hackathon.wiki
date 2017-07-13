Table name: `ecstore.product.search_products`

Parameters:  

| Key             | Type   | Required | Description                                                           | Example            |
|-----------------|--------|----------|-----------------------------------------------------------------------|--------------------|
| categoryId      | string | false    | Search from the specified category                                    | `152981802`        |
| storeId         | string | false    | Search from the specified store                                       | `miu-star`         |
| storeIds        | string | false    | Search from multiple specified stores , separated by comma            | `miu-star,hanshin` |
| keyword         | string | false    | Key word used to search                                               | `隨身碟`           |
| start           | string | false    | Pagination index, start from 1                                        | `1`                |
| count           | string | false    | Limit number of return items                                          | `50`               |
| minPrice        | string | false    | The lower price bound                                                 | `500`              |
| maxPrice        | string | false    | The upper price bound                                                 | `9999`             |

Sample Query:  
```yql
select * from ecstore.product.search_products where categoryId="152981801"
```

Sample response:  
```json
{
 "query": {
  "count": 1,
  "created": "2017-07-13T08:25:11Z",
  "lang": "en-US",
  "diagnostics": {
   "publiclyCallable": "true",
   "user-time": "1",
   "service-time": "0",
   "build-version": "2.0.164"
  },
  "results": {
   "table": {
    "hash": "39e64c2d24a42747f137012b48a05eb2",
    "name": "ecstore.product.search_products",
    "security": "ANY",
    "meta": {
     "author": "Yahoo!",
     "description": "Yahoo! EC Store, search products with different filters.",
     "documentationURL": "None",
     "sampleQuery": "select * from ecstore.product.search_products where categoryId=\"152981801\""
    },
    "request": {
     "select": {
      "key": [
       {
        "name": "categoryId",
        "type": "xs:string"
       },
       {
        "name": "storeId",
        "type": "xs:string"
       },
       {
        "name": "storeIds",
        "type": "xs:string"
       },
       {
        "name": "storeCategoryId",
        "type": "xs:string"
       },
       {
        "name": "keyword",
        "type": "xs:string"
       },
       {
        "name": "start",
        "type": "xs:string"
       },
       {
        "name": "count",
        "type": "xs:string"
       },
       {
        "name": "minPrice",
        "type": "xs:string"
       },
       {
        "name": "maxPrice",
        "type": "xs:string"
       },
       {
        "name": "sortBy",
        "type": "xs:string"
       },
       {
        "name": "sortOrder",
        "type": "xs:string"
       },
       {
        "name": "filters",
        "type": "xs:string"
       },
       {
        "name": "filterAdult",
        "type": "xs:string"
       },
       {
        "name": "cityCodes",
        "type": "xs:string"
       },
       {
        "name": "zipCodes",
        "type": "xs:string"
       },
       {
        "name": "excludeStoreIds",
        "type": "xs:string"
       },
       {
        "name": "includeAds",
        "type": "xs:string"
       }
      ]
     }
    }
   }
  }
 }
}
```