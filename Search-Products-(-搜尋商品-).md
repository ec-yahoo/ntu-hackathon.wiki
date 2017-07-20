### Usage
Search product according to conditions and/or keywords

### Table name
`ecstore.product.search_products`

### Parameters 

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

### Sample Query
```yql
select * from ecstore.product.search_products where categoryId="152981801"
```

### Sample response
url : http://partner.yql.yahoo.com:4080/v1/public/yql?q=select%20*%20from%20ecstore.category.get_category%20where%20categoryId%20%3D%222144871583%22&format=json

```json
{
 "query": {
  "count": 1,
  "created": "2017-07-13T09:18:46Z",
  "lang": "en-US",
  "results": {
   "Response": {
    "Status": "ok",
    "Result": {
     "products": {
      "total": 778118,
      "product": [
       {
        "productId": "p0919131046526",
        "productName": "T恤 素面 運動服 球衣 台灣製吸濕排汗鳥眼透氣休閒上衣【S06G6350】現貨+預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152982021",
          "152982023",
          "152982024"
         ]
        },
        "price": "390.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/r67.YGiqhDIyMgmghtlb2g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0919131046526-item-5662xf3x0500x0500-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/yXunyXPdieVgATtFVTetgA--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0919131046526-item-5662xf3x0500x0500-m.jpg",
        "scSaleRank": "1831",
        "scSaleRank7": "11",
        "saleRank": "1664",
        "saleRank7": "21",
        "listPrice": "580.0",
        "updateTime": "1498625246",
        "startTime": "1493740710",
        "store": {
         "storeId": "bestshop",
         "storeName": "BESTshop",
         "isSuperior": "0",
         "ratingAvg": "8.8",
         "ratingPeople": "525"
        },
        "attributes": [
         "ccinstall",
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "限量搶購⭐現貨專區全面5折",
         "price": 195,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186200&sid=bestshop",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.5",
        "ratingCount": "119"
       },
       {
        "productId": "p0232132288609",
        "productName": "【101原創】台灣製．經典水洗原色V領素T恤上衣(女)共7色",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981803",
          "152981804",
          "152981806"
         ]
        },
        "price": "249.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/gztisQs.QfEJnflsbZh8ZQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0232132288609-item-3533xf3x0600x0600-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/_LXQ5bMCOvgKDh.5PEZJhw--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0232132288609-item-3533xf3x0600x0600-m.jpg",
        "scSaleRank": "1101",
        "scSaleRank7": "18",
        "saleRank": "880",
        "saleRank7": "15",
        "listPrice": "274.0",
        "updateTime": "1499761438",
        "startTime": "1496841883",
        "store": {
         "storeId": "101orginal",
         "storeName": "101原創 旗艦店",
         "isSuperior": "0",
         "ratingAvg": "7.9",
         "ratingPeople": "81"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "101原創★好評再加碼！全館滿$699現折$100",
         "price": 216,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/pricePromo?promotion_id=2190610&sid=101orginal",
         "shortDescription": "滿699元折$100"
        },
        "ads": [],
        "rating": "4.4",
        "ratingCount": "7"
       },
       {
        "productId": "p033818971881",
        "productName": "細肩帶洞洞涼爽內衣*無鋼圈內衣*居家休閒瑜珈內衣-魔法ｅ裳-B015-2",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152982118",
          "152982122",
          "19495430"
         ]
        },
        "price": "390.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ER9OBaO703_9GKQ9ija3gA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033818971881-item-3709xf3x0600x0600-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/AjvIk0ppT0BrAa7QqNUcNA--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p033818971881-item-3709xf3x0600x0600-m.jpg",
        "scSaleRank": "623",
        "scSaleRank7": "168",
        "saleRank": "601",
        "saleRank7": "155",
        "listPrice": "880.0",
        "updateTime": "1499937037",
        "startTime": "1358084704",
        "store": {
         "storeId": "magic_e",
         "storeName": "魔法ｅ裳",
         "isSuperior": "0",
         "ratingAvg": "9.4",
         "ratingPeople": "686"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "任選一件199！",
         "price": 199,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2187758&sid=magic_e",
         "shortDescription": "任選1件$199"
        },
        "ads": [],
        "rating": "4.8",
        "ratingCount": "189"
       },
       {
        "productId": "p0084108837891",
        "productName": "MIUSTAR 多色雙口袋竹節棉開襟外套(共7色)【ND2959GW】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981921",
          "152981935"
         ]
        },
        "price": "299.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/zXBKKDNhGI9OIUcLCbCS2w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084108837891-item-6722xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/.6UCJwg41JN1bI.2o2h56g--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084108837891-item-6722xf3x1000x1000-m.jpg",
        "scSaleRank": "563",
        "scSaleRank7": "184",
        "saleRank": "480",
        "saleRank7": "127",
        "listPrice": "499.0",
        "updateTime": "1499751606",
        "startTime": "1493270451",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 150,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.4",
        "ratingCount": "132"
       },
       {
        "productId": "p0919131046593",
        "productName": "背心 素T 運動服 球衣 台灣製吸濕排汗鳥眼透氣休閒上衣【S06G6363】現貨+預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152982021",
          "152982035"
         ]
        },
        "price": "380.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/nbkM6cYx9V8LGEisA.u3FA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0919131046593-item-9735xf3x0500x0500-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/GSIAmYaK.aZ.JsrGI3Lenw--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0919131046593-item-9735xf3x0500x0500-m.jpg",
        "scSaleRank": "472",
        "scSaleRank7": "4",
        "saleRank": "452",
        "saleRank7": "5",
        "listPrice": "580.0",
        "updateTime": "1498625381",
        "startTime": "1493740710",
        "store": {
         "storeId": "bestshop",
         "storeName": "BESTshop",
         "isSuperior": "0",
         "ratingAvg": "8.8",
         "ratingPeople": "525"
        },
        "attributes": [
         "ccinstall",
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "限量搶購⭐現貨專區全面5折",
         "price": 190,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186200&sid=bestshop",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.3",
        "ratingCount": "38"
       },
       {
        "productId": "p0084133288597",
        "productName": "MIUSTAR 氣質下襬袖接蕾絲網紗透膚外套(共2色)【NE2367WP】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981921",
          "152981935"
         ]
        },
        "price": "390.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Y5lf_g5vBsz93ycfgMPUZw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084133288597-item-3262xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/WDaaABGFxvVJWhbGa3MlmQ--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084133288597-item-3262xf3x1000x1000-m.jpg",
        "scSaleRank": "514",
        "scSaleRank7": "125",
        "saleRank": "439",
        "saleRank7": "135",
        "listPrice": "590.0",
        "updateTime": "1499753870",
        "startTime": "1496031025",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 195,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.3",
        "ratingCount": "20"
       },
       {
        "productId": "p0984105815836",
        "productName": "清新雪紡彈性短褲-O-Rainbow【A488592】",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981889",
          "152981890",
          "152981892"
         ]
        },
        "price": "250.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/NK2ags7IMRkDNdHMiMiHrg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0984105815836-item-7077xf3x0500x0500-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/TbqE1AAebF3qhVCdm5r2Cg--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0984105815836-item-7077xf3x0500x0500-m.jpg",
        "scSaleRank": "447",
        "scSaleRank7": "77",
        "saleRank": "432",
        "saleRank7": "71",
        "listPrice": "500.0",
        "updateTime": "1499928687",
        "startTime": "1492650609",
        "store": {
         "storeId": "bigi0107888",
         "storeName": "Rainbow Shop",
         "isSuperior": "0",
         "ratingAvg": "7.9",
         "ratingPeople": "3935"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "爆殺！只要175",
         "price": 175,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2191969&sid=bigi0107888",
         "shortDescription": "任選1件$175"
        },
        "ads": [],
        "rating": "4.1",
        "ratingCount": "69"
       },
       {
        "productId": "p0242135035111",
        "productName": "綜藝玩很大Mr.Player【三代玩T】黑",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152982021",
          "152982023",
          "152982024"
         ]
        },
        "price": "599.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Yl4ghOmvPnZLYdiWfH0YzA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0242135035111-item-3991xf3x1400x0810-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/e.m24X3cwK6xSN84DYDTIw--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0242135035111-item-3991xf3x1400x0810-m.jpg",
        "scSaleRank": "480",
        "scSaleRank7": "45",
        "saleRank": "390",
        "saleRank7": "36",
        "listPrice": "0.0",
        "updateTime": "1499342430",
        "startTime": "1497958462",
        "store": {
         "storeId": "howkan",
         "storeName": "Howkan商城",
         "isSuperior": "0",
         "ratingAvg": "9.4",
         "ratingPeople": "409"
        },
        "attributes": [
         "cc",
         "cvspay"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "綜藝玩很大Mr.Player【三代玩T】兩件1000元",
         "price": 500,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2179858&sid=howkan",
         "shortDescription": null
        },
        "ads": [],
        "rating": "4.8",
        "ratingCount": "33"
       },
       {
        "productId": "p0084123679328",
        "productName": "MIUSTAR 正韓．單邊肩帶口袋寬版棉質上衣(共4色)【NE0203PG】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981803",
          "152981804",
          "152981806"
         ]
        },
        "price": "320.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/BqYU0QNgTsqN4.Y9yQVB3g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084123679328-item-5613xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/GFvk237U3a5Jt21KxKK0Bw--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084123679328-item-5613xf3x1000x1000-m.jpg",
        "scSaleRank": "419",
        "scSaleRank7": "120",
        "saleRank": "392",
        "saleRank7": "77",
        "listPrice": "520.0",
        "updateTime": "1499752251",
        "startTime": "1487646219",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 160,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.4",
        "ratingCount": "121"
       },
       {
        "productId": "p0084133288711",
        "productName": "MIUSTAR 荷葉袖金線花刺繡領三角鏤空雪紡上衣(共2色)【NE2310ES】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981803",
          "152981811",
          "152981813"
         ]
        },
        "price": "480.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/3.Ga97WDBeVf2I05YuMCDw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084133288711-item-3360xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/TrgG6pPQCj7X00vzs6lqOg--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084133288711-item-3360xf3x1000x1000-m.jpg",
        "scSaleRank": "449",
        "scSaleRank7": "122",
        "saleRank": "375",
        "saleRank7": "75",
        "listPrice": "680.0",
        "updateTime": "1499753853",
        "startTime": "1496031014",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 240,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.5",
        "ratingCount": "24"
       },
       {
        "productId": "p0242135035360",
        "productName": "綜藝玩很大Mr.Player【三代玩T】黃",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152982021",
          "152982023",
          "152982024"
         ]
        },
        "price": "599.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/bB3xgdV.N8W9Nb0_S._PRg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0242135035360-item-7631xf3x1400x0810-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/MCy0wHBT.gMxUrRuPuua6Q--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0242135035360-item-7631xf3x1400x0810-m.jpg",
        "scSaleRank": "436",
        "scSaleRank7": "56",
        "saleRank": "363",
        "saleRank7": "46",
        "listPrice": "0.0",
        "updateTime": "1499342460",
        "startTime": "1497958686",
        "store": {
         "storeId": "howkan",
         "storeName": "Howkan商城",
         "isSuperior": "0",
         "ratingAvg": "9.4",
         "ratingPeople": "409"
        },
        "attributes": [
         "cc",
         "cvspay"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "綜藝玩很大Mr.Player【三代玩T】兩件1000元",
         "price": 500,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2179858&sid=howkan",
         "shortDescription": null
        },
        "ads": [],
        "rating": "5.0",
        "ratingCount": "33"
       },
       {
        "productId": "p0232132728113",
        "productName": "【101原創】台灣製．經典水洗原色圓領素T恤上衣(男)共7色",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152982021",
          "152982023",
          "152982024"
         ]
        },
        "price": "249.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/h7.JLnFTYasP9nvK1hZNdQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0232132728113-item-1345xf3x0600x0600-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/VYj6ohfEM59c_nsluFPFVg--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0232132728113-item-1345xf3x0600x0600-m.jpg",
        "scSaleRank": "539",
        "scSaleRank7": "24",
        "saleRank": "389",
        "saleRank7": "13",
        "listPrice": "274.0",
        "updateTime": "1499927895",
        "startTime": "1496841849",
        "store": {
         "storeId": "101orginal",
         "storeName": "101原創 旗艦店",
         "isSuperior": "0",
         "ratingAvg": "7.9",
         "ratingPeople": "81"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "101原創★好評再加碼！全館滿$699現折$100",
         "price": 216,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/pricePromo?promotion_id=2190610&sid=101orginal",
         "shortDescription": "滿699元折$100"
        },
        "ads": [],
        "rating": "4.2",
        "ratingCount": "13"
       },
       {
        "productId": "p0984130524847",
        "productName": "腰間鬆緊綁帶雪紡寬褲-AA-Rainbow【A932921】",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981889",
          "152981896",
          "152981897"
         ]
        },
        "price": "350.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/nqH_Y_SUlmOMrPFN66B4mQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0984130524847-item-1940xf3x0500x0500-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/GjIOzQQk_8Sm8ntJAG51dw--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0984130524847-item-1940xf3x0500x0500-m.jpg",
        "scSaleRank": "518",
        "scSaleRank7": "120",
        "saleRank": "402",
        "saleRank7": "73",
        "listPrice": "700.0",
        "updateTime": "1496285311",
        "startTime": "1493255136",
        "store": {
         "storeId": "bigi0107888",
         "storeName": "Rainbow Shop",
         "isSuperior": "0",
         "ratingAvg": "7.9",
         "ratingPeople": "3935"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "爆殺！只要175",
         "price": 175,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2191969&sid=bigi0107888",
         "shortDescription": "任選1件$175"
        },
        "ads": [],
        "rating": "4.4",
        "ratingCount": "71"
       },
       {
        "productId": "p0084129086328",
        "productName": "MIUSTAR 清新可愛領小粉花刺繡棉質上衣(共2色)【NE1279RR】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981803",
          "152981804",
          "152981806"
         ]
        },
        "price": "280.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/TqSknV8J.1a41JqMvaJMJQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084129086328-item-9431xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/HROk5tATIliqWB.uBbHc7w--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084129086328-item-9431xf3x1000x1000-m.jpg",
        "scSaleRank": "346",
        "scSaleRank7": "109",
        "saleRank": "345",
        "saleRank7": "61",
        "listPrice": "480.0",
        "updateTime": "1499752880",
        "startTime": "1491879765",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 140,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.4",
        "ratingCount": "164"
       },
       {
        "productId": "p0000133400163",
        "productName": "糖罐子點點接布皮標反摺袖上衣→預購【E44206】",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981803",
          "152981804",
          "152981806"
         ]
        },
        "price": "350.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/vYYV4zxnPnZ.OHiL2ndOeA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000133400163-item-0380xf3x0600x0600-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/LMjxv92Ypg9BI.ok3Dnavg--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000133400163-item-0380xf3x0600x0600-m.jpg",
        "scSaleRank": "361",
        "scSaleRank7": "81",
        "saleRank": "355",
        "saleRank7": "57",
        "listPrice": "650.0",
        "updateTime": "1499828634",
        "startTime": "1496201927",
        "store": {
         "storeId": "jacky5318",
         "storeName": "糖罐子",
         "isSuperior": "0",
         "ratingAvg": "8.5",
         "ratingPeople": "6885"
        },
        "attributes": [
         "ccinstall",
         "cczeroint",
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "★任二件388元★",
         "price": 194,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2190171&sid=jacky5318",
         "shortDescription": "任選2件$388"
        },
        "ads": [],
        "rating": "4.1",
        "ratingCount": "19"
       },
       {
        "productId": "p0590133438682",
        "productName": "BOBO小中大尺碼【10628】滑布料鬆緊褲頭寬褲七分褲-S-6L-共3色",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981957",
          "152981968",
          "152981971"
         ]
        },
        "price": "259.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/_EjDPS5qe_FKr3V3w8DRKQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0590133438682-item-6773xf3x0600x0600-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/K5iC8EhE8vG3YOoVljNziQ--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0590133438682-item-6773xf3x0600x0600-m.jpg",
        "scSaleRank": "396",
        "scSaleRank7": "98",
        "saleRank": "356",
        "saleRank7": "89",
        "listPrice": "690.0",
        "updateTime": "1499819588",
        "startTime": "1496221151",
        "store": {
         "storeId": "bobo.",
         "storeName": "BOBO小中大尺碼",
         "isSuperior": "0",
         "ratingAvg": "9.1",
         "ratingPeople": "3752"
        },
        "attributes": [
         "ccinstall",
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "新品專區６９折",
         "price": 179,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2152665&sid=bobo.",
         "shortDescription": "滿1件69折"
        },
        "ads": [],
        "rating": "4.5",
        "ratingCount": "26"
       },
       {
        "productId": "p0084125361324",
        "productName": "MIUSTAR 涼感絲微透細直線壓紋寬褲(共4色)【ND2961GW】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981889",
          "152981896",
          "152981897"
         ]
        },
        "price": "320.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/2NWYWJ28qB867EP.bNJehw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084125361324-item-9189xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/_ntEEMT4sFUfSmSr_qWJtQ--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084125361324-item-9189xf3x1000x1000-m.jpg",
        "scSaleRank": "444",
        "scSaleRank7": "143",
        "saleRank": "352",
        "saleRank7": "98",
        "listPrice": "520.0",
        "updateTime": "1499751618",
        "startTime": "1487649007",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 160,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.4",
        "ratingCount": "89"
       },
       {
        "productId": "p0084126815785",
        "productName": "MIUSTAR 壓摺鬆緊腰立體紋路雪紡寬褲(共3色)【NE0753PG】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981889",
          "152981896",
          "152981897"
         ]
        },
        "price": "320.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/uUH3PiklIGk_q0BDM73XSg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126815785-item-2030xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/x4mzHGSwZ_JdboAhq9ONmw--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126815785-item-2030xf3x1000x1000-m.jpg",
        "scSaleRank": "342",
        "scSaleRank7": "83",
        "saleRank": "332",
        "saleRank7": "40",
        "listPrice": "520.0",
        "updateTime": "1499752242",
        "startTime": "1489462597",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 160,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.4",
        "ratingCount": "136"
       },
       {
        "productId": "p0084132811500",
        "productName": "MIUSTAR 度假也要當女神鉤織印花磨砂雪紡上衣(共1色)【NE2225WP】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981803",
          "152981811",
          "152981813"
         ]
        },
        "price": "690.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/k0kLPGWEvRw8jEDhZBc1Vg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084132811500-item-4910xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/5vxng2jo6Xdmgurx7twu3w--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084132811500-item-4910xf3x1000x1000-m.jpg",
        "scSaleRank": "323",
        "scSaleRank7": "90",
        "saleRank": "332",
        "saleRank7": "71",
        "listPrice": "890.0",
        "updateTime": "1499753502",
        "startTime": "1495508543",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 345,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.1",
        "ratingCount": "18"
       },
       {
        "productId": "p0084133288531",
        "productName": "MIUSTAR 民族風拼接布蕾絲流蘇棉麻外套(共2色)【NE2360SX】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981921",
          "152981935"
         ]
        },
        "price": "520.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/szMfkm2STkM2B3pAgznXQA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084133288531-item-6841xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/s8aX9oZJ4zeaZKscAZQuow--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084133288531-item-6841xf3x1000x1000-m.jpg",
        "scSaleRank": "392",
        "scSaleRank7": "104",
        "saleRank": "337",
        "saleRank7": "87",
        "listPrice": "720.0",
        "updateTime": "1498730528",
        "startTime": "1496031025",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 260,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.5",
        "ratingCount": "22"
       },
       {
        "productId": "p038835754805",
        "productName": "(現貨)影片(天然矽膠+生物烤膠)水陸型式隱形胸罩貼SGS 通過☆隱形胸罩☆nubra型",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152982118",
          "152982122",
          "152982128"
         ]
        },
        "price": "284.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/vY92GdUs.VtrWQazpok0PA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p038835754805-item-1139xf3x0350x0350-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/q5XwYOsSZZfKlZxzgrxSmQ--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p038835754805-item-1139xf3x0350x0350-m.jpg",
        "scSaleRank": "347",
        "scSaleRank7": "71",
        "saleRank": "329",
        "saleRank7": "75",
        "listPrice": "399.0",
        "updateTime": "1499737061",
        "startTime": "1492765966",
        "store": {
         "storeId": "loveplay",
         "storeName": "Peach Love 蜜桃洋房",
         "isSuperior": "0",
         "ratingAvg": "9.4",
         "ratingPeople": "368"
        },
        "attributes": [
         "ccinstall",
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "隱形胸罩nubra ７折！",
         "price": 199,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2162847&sid=loveplay",
         "shortDescription": "滿1件7折"
        },
        "ads": [],
        "rating": "4.7",
        "ratingCount": "235"
       },
       {
        "productId": "p0084123679333",
        "productName": "MIUSTAR 雙V領文青粗細條混棉麻上衣(共4色)【ND2565LS】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981803",
          "152981833",
          "152981836"
         ]
        },
        "price": "320.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/bPFSkDN4KY.S02fiogf9UQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084123679333-item-6489xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/wAt6Xk7LJWR5Ke9Qr8jJOA--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084123679333-item-6489xf3x1000x1000-m.jpg",
        "scSaleRank": "371",
        "scSaleRank7": "121",
        "saleRank": "311",
        "saleRank7": "64",
        "listPrice": "520.0",
        "updateTime": "1499749964",
        "startTime": "1486436956",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 160,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.1",
        "ratingCount": "155"
       },
       {
        "productId": "p0000126826454",
        "productName": "★工廠回饋↘破盤價★【五折價$199】糖罐子純色口袋短褲→預購【KK4676】",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981889",
          "152981890",
          "152981892"
         ]
        },
        "price": "398.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xBR4moOrTz7iI5Zy23mDjg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000126826454-item-7702xf3x0600x0600-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/MS_1ktnz0uE.gMFov91Stg--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000126826454-item-7702xf3x0600x0600-m.jpg",
        "scSaleRank": "342",
        "scSaleRank7": "66",
        "saleRank": "307",
        "saleRank7": "42",
        "listPrice": "698.0",
        "updateTime": "1499763698",
        "startTime": "1489466958",
        "store": {
         "storeId": "jacky5318",
         "storeName": "糖罐子",
         "isSuperior": "0",
         "ratingAvg": "8.5",
         "ratingPeople": "6885"
        },
        "attributes": [
         "ccinstall",
         "cczeroint",
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "春夏優惠專區★五折★",
         "price": 199,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2190335&sid=jacky5318",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.6",
        "ratingCount": "88"
       },
       {
        "productId": "p0084132150019",
        "productName": "MIUSTAR 多色後扣式圓領花花刺繡雪紡背心(共4色)【NE2126PW】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981803",
          "152981811",
          "152981812"
         ]
        },
        "price": "390.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/OPCTMXlviW.wW8bgOsDstA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084132150019-item-3395xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/EHQdO.iaHOeWdpJu33Kmgg--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084132150019-item-3395xf3x1000x1000-m.jpg",
        "scSaleRank": "305",
        "scSaleRank7": "87",
        "saleRank": "320",
        "saleRank7": "53",
        "listPrice": "590.0",
        "updateTime": "1499753499",
        "startTime": "1494904253",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 195,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.1",
        "ratingCount": "35"
       },
       {
        "productId": "p0084132157092",
        "productName": "MIUSTAR 兩件式！白色棉質上衣+交叉綁繩棉麻連身裙(共2色)【NE2033RZ】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981870",
          "152984787"
         ]
        },
        "price": "480.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/yUk0hq7T.yZjdQKwiGHylg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084132157092-item-1613xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/HQuVK2U3aNJCAKNW8hWZwg--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084132157092-item-1613xf3x1000x1000-m.jpg",
        "scSaleRank": "297",
        "scSaleRank7": "73",
        "saleRank": "313",
        "saleRank7": "66",
        "listPrice": "680.0",
        "updateTime": "1499753464",
        "startTime": "1494903358",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 240,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "3.8",
        "ratingCount": "31"
       },
       {
        "productId": "p0232132169684",
        "productName": "【101原創】台灣製．free T恤上衣(男女適穿)-7201026",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152982021",
          "152982023",
          "152982024"
         ]
        },
        "price": "290.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/okbuy7YMaeHKIeLb1obysQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0232132169684-item-9908xf3x0740x0740-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/o0nTQr2EIRkoAiIk7GmD4Q--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0232132169684-item-9908xf3x0740x0740-m.jpg",
        "scSaleRank": "423",
        "scSaleRank7": "9",
        "saleRank": "319",
        "saleRank7": "8",
        "listPrice": "429.0",
        "updateTime": "1499737046",
        "startTime": "1499737071",
        "store": {
         "storeId": "101orginal",
         "storeName": "101原創 旗艦店",
         "isSuperior": "0",
         "ratingAvg": "7.9",
         "ratingPeople": "81"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "101原創★好評再加碼！全館滿$699現折$100",
         "price": 257,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/pricePromo?promotion_id=2190610&sid=101orginal",
         "shortDescription": "滿699元折$100"
        },
        "ads": [],
        "rating": "4.8",
        "ratingCount": "4"
       },
       {
        "productId": "p0291130804793",
        "productName": "Gildan正品【DIFF】2017夏季新款經典素T 短袖T恤 情侶裝 情侶衣 短袖上衣 大學T【T120】",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152982021",
          "152982023",
          "152982024"
         ]
        },
        "price": "99.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/TmMf8aeAr1sSbK4b97n9Zw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0291130804793-item-3000xf3x0600x0600-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Sp8Bvi4aRRBW.OvDeDJWJQ--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0291130804793-item-3000xf3x0600x0600-m.jpg",
        "scSaleRank": "361",
        "scSaleRank7": "87",
        "saleRank": "309",
        "saleRank7": "70",
        "listPrice": "198.0",
        "updateTime": "1498879085",
        "startTime": "1493454397",
        "store": {
         "storeId": "diff",
         "storeName": "DIFF",
         "isSuperior": "0",
         "ratingAvg": "8.1",
         "ratingPeople": "1692"
        },
        "attributes": [
         "ccinstall",
         "cczeroint",
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "購物滿2000元現折200元+免運",
         "price": 90,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/pricePromo?promotion_id=2178879&sid=diff",
         "shortDescription": "滿2000元折$200"
        },
        "ads": {
         "hasHighlightAd": 1
        },
        "rating": "4.5",
        "ratingCount": "68"
       },
       {
        "productId": "p0984126981880",
        "productName": "簡約立體壓摺寬褲-J-Rainbow【A06785】",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981889",
          "152981896",
          "152981897"
         ]
        },
        "price": "390.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/yCtVXHaPWHMDUYRSb9_IrQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0984126981880-item-1284xf3x0500x0500-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/AIPmT0PCzSnbYmvTVR6unQ--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0984126981880-item-1284xf3x0500x0500-m.jpg",
        "scSaleRank": "422",
        "scSaleRank7": "99",
        "saleRank": "338",
        "saleRank7": "55",
        "listPrice": "780.0",
        "updateTime": "1496643816",
        "startTime": "1489626967",
        "store": {
         "storeId": "bigi0107888",
         "storeName": "Rainbow Shop",
         "isSuperior": "0",
         "ratingAvg": "7.9",
         "ratingPeople": "3935"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "爆殺！只要175",
         "price": 175,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2191969&sid=bigi0107888",
         "shortDescription": "任選1件$175"
        },
        "ads": [],
        "rating": "4.3",
        "ratingCount": "160"
       },
       {
        "productId": "p0084130956199",
        "productName": "MIUSTAR 正韓‧甜美百搭挺版荷葉袖棉質上衣(共4色)【NE1725RE】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981803",
          "152981804",
          "152981806"
         ]
        },
        "price": "460.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/_rhXAbU2jiwLkLvZtKOhGw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084130956199-item-2597xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/qHhqA_ConGRYf5s24ajxJg--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084130956199-item-2597xf3x1000x1000-m.jpg",
        "scSaleRank": "302",
        "scSaleRank7": "76",
        "saleRank": "282",
        "saleRank7": "52",
        "listPrice": "660.0",
        "updateTime": "1499753470",
        "startTime": "1493694462",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 230,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.3",
        "ratingCount": "62"
       },
       {
        "productId": "p0084130337160",
        "productName": "MIUSTAR 休閒百搭雙線條親膚舒適短袖棉質上衣(共4色)【NE1581RX】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981803",
          "152981804",
          "152981806"
         ]
        },
        "price": "350.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/AGB8ZLGzZ6yIL9TkLvmqAQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084130337160-item-2681xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/QndDChx_rsDHzNWzCNCong--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084130337160-item-2681xf3x1000x1000-m.jpg",
        "scSaleRank": "360",
        "scSaleRank7": "113",
        "saleRank": "270",
        "saleRank7": "64",
        "listPrice": "550.0",
        "updateTime": "1499753510",
        "startTime": "1493089036",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 175,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.4",
        "ratingCount": "54"
       },
       {
        "productId": "p0000133808784",
        "productName": "老闆訂錯價!!!【五折價$250】糖罐子抓褶造型V型開領雪紡衫→預購【E44768】",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981803",
          "152981811",
          "152981813"
         ]
        },
        "price": "499.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/BJpYclaNSrQVrj2Wo8j77Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000133808784-item-1984xf3x0600x0600-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/CPsyt0ZFkv408aaG_a2SkA--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000133808784-item-1984xf3x0600x0600-m.jpg",
        "scSaleRank": "293",
        "scSaleRank7": "67",
        "saleRank": "275",
        "saleRank7": "140",
        "listPrice": "799.0",
        "updateTime": "1499762882",
        "startTime": "1496719779",
        "store": {
         "storeId": "jacky5318",
         "storeName": "糖罐子",
         "isSuperior": "0",
         "ratingAvg": "8.5",
         "ratingPeople": "6885"
        },
        "attributes": [
         "ccinstall",
         "cczeroint",
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "春夏優惠專區★五折★",
         "price": 250,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2190335&sid=jacky5318",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.1",
        "ratingCount": "15"
       },
       {
        "productId": "p090781014350",
        "productName": "男生排汗彈力上衣夏日中空紗肌膚涼感輕量衣吸濕排汗-MIT(5色可選)【Daima黛瑪】",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152982118",
          "152982122",
          "152982120"
         ]
        },
        "price": "290.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/a1CHaSHy0b.8CfbZ.dhkUw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p090781014350-item-3860xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Gu6Y.qYceGWy.4vKeQMDhA--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p090781014350-item-3860xf3x1000x1000-m.jpg",
        "scSaleRank": "279",
        "scSaleRank7": "6",
        "saleRank": "273",
        "saleRank7": "4",
        "listPrice": "390.0",
        "updateTime": "1499394766",
        "startTime": "1436867525",
        "store": {
         "storeId": "shinshaang",
         "storeName": "黛瑪Daima",
         "isSuperior": "0",
         "ratingAvg": "9.3",
         "ratingPeople": "529"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "零束縛讓運動更舒適自在(均一價$128)",
         "price": 128,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2187866&sid=shinshaang",
         "shortDescription": "任選1件$128"
        },
        "ads": [],
        "rating": "4.8",
        "ratingCount": "155"
       },
       {
        "productId": "p0084132811562",
        "productName": "MIUSTAR 綁帶荷葉立領花花刺繡雪紡背心(共4色)【NE2256PW】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981803",
          "152981811",
          "152981812"
         ]
        },
        "price": "390.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Ihh7LrMS9rVEp2GrXWiskw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084132811562-item-0198xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/yJCpkBibXvpYejlNDJBzyQ--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084132811562-item-0198xf3x1000x1000-m.jpg",
        "scSaleRank": "248",
        "scSaleRank7": "57",
        "saleRank": "284",
        "saleRank7": "47",
        "listPrice": "590.0",
        "updateTime": "1499753495",
        "startTime": "1495508537",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 195,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.4",
        "ratingCount": "18"
       },
       {
        "productId": "p0000126185606",
        "productName": "【五折價$375】糖罐子皮標口袋毛邊抽繩縮腰長褲→預購【KK5127】",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981889",
          "152981896",
          "152981898"
         ]
        },
        "price": "750.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/VgC37k.SkyWPNITWjgUHhQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000126185606-item-6412xf3x0600x0600-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Qkr1QtyiOIS2StYi13Y2Vg--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000126185606-item-6412xf3x0600x0600-m.jpg",
        "scSaleRank": "480",
        "scSaleRank7": "111",
        "saleRank": "435",
        "saleRank7": "93",
        "listPrice": "1050.0",
        "updateTime": "1488853403",
        "startTime": "1488856961",
        "store": {
         "storeId": "jacky5318",
         "storeName": "糖罐子",
         "isSuperior": "0",
         "ratingAvg": "8.5",
         "ratingPeople": "6885"
        },
        "attributes": [
         "ccinstall",
         "cczeroint",
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "春夏優惠專區★五折★",
         "price": 375,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2190335&sid=jacky5318",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.4",
        "ratingCount": "177"
       },
       {
        "productId": "p0000132079342",
        "productName": "【五折價$295】糖罐子純色口袋抽繩縮腰短褲→預購【KK5302】",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981889",
          "152981890",
          "152981892"
         ]
        },
        "price": "590.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/gy22V2xUcinwmbYL0puwSw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000132079342-item-6724xf3x0600x0600-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/0pWoq_ExP68BJ_0lFxSdQA--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000132079342-item-6724xf3x0600x0600-m.jpg",
        "scSaleRank": "232",
        "scSaleRank7": "55",
        "saleRank": "289",
        "saleRank7": "42",
        "listPrice": "890.0",
        "updateTime": "1499171573",
        "startTime": "1494901409",
        "store": {
         "storeId": "jacky5318",
         "storeName": "糖罐子",
         "isSuperior": "0",
         "ratingAvg": "8.5",
         "ratingPeople": "6885"
        },
        "attributes": [
         "ccinstall",
         "cczeroint",
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "春夏優惠專區★五折★",
         "price": 295,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2190335&sid=jacky5318",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.6",
        "ratingCount": "17"
       },
       {
        "productId": "p0338682582",
        "productName": "洞洞涼爽內衣*無鋼圈内衣*瑜珈路跑有氧運動內衣-魔法ｅ裳-B005-2",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152982118",
          "152982122",
          "19495430"
         ]
        },
        "price": "390.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/QPIyC55.CEa4QIUUswoFuw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0338682582-item-2063xf3x0600x0600-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/cZztGIv7c0KMv_QBW4L9Pw--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0338682582-item-2063xf3x0600x0600-m.jpg",
        "scSaleRank": "256",
        "scSaleRank7": "69",
        "saleRank": "245",
        "saleRank7": "66",
        "listPrice": "880.0",
        "updateTime": "1499936767",
        "startTime": "1415867168",
        "store": {
         "storeId": "magic_e",
         "storeName": "魔法ｅ裳",
         "isSuperior": "0",
         "ratingAvg": "9.4",
         "ratingPeople": "686"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "任選一件199！",
         "price": 199,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2187758&sid=magic_e",
         "shortDescription": "任選1件$199"
        },
        "ads": [],
        "rating": "4.6",
        "ratingCount": "56"
       },
       {
        "productId": "p0368131771716",
        "productName": "超薄隱形襪韓版蕾絲花邊純棉淺口女船襪矽膠防滑短襪子",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981991",
          "152982008",
          "152982009"
         ]
        },
        "price": "98.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/favzvUv3lQJmZus_qHxmpw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0368131771716-item-9994xf3x0500x0500-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/m8y0ojNFnPnf6SlkvMy8dQ--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0368131771716-item-9994xf3x0500x0500-m.jpg",
        "scSaleRank": "298",
        "scSaleRank7": "61",
        "saleRank": "249",
        "saleRank7": "53",
        "listPrice": "680.0",
        "updateTime": "1499658389",
        "startTime": "1494465231",
        "store": {
         "storeId": "21fine",
         "storeName": "21精品館",
         "isSuperior": "0",
         "ratingAvg": "8.6",
         "ratingPeople": "87"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": [],
        "ads": [],
        "rating": "4.4",
        "ratingCount": "59"
       },
       {
        "productId": "p0084123681937",
        "productName": "MIUSTAR 韓國率性刷破抽鬚附皮帶牛仔短褲(共2色)【NE0185LS】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981889",
          "152981890",
          "152985017"
         ]
        },
        "price": "350.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Qz7DeCKE9hE6Pygij22rUQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084123681937-item-8679xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Bdompt4kyAZKIaRQTRUhJg--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084123681937-item-8679xf3x1000x1000-m.jpg",
        "scSaleRank": "289",
        "scSaleRank7": "94",
        "saleRank": "242",
        "saleRank7": "50",
        "listPrice": "550.0",
        "updateTime": "1499752259",
        "startTime": "1487041199",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 175,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "3.9",
        "ratingCount": "124"
       },
       {
        "productId": "p0084127415490",
        "productName": "MIUSTAR 正韓‧清新好感洗滌雙V竹節棉洋裝(共3色)【NE0804RE】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981857",
          "152981862"
         ]
        },
        "price": "320.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/aMXaYbAe0fgMLIXVkpS0kg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084127415490-item-5464xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/6e5IyaUOSzf52AvH3FBeSw--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084127415490-item-5464xf3x1000x1000-m.jpg",
        "scSaleRank": "279",
        "scSaleRank7": "65",
        "saleRank": "247",
        "saleRank7": "46",
        "listPrice": "520.0",
        "updateTime": "1499842505",
        "startTime": "1490068616",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 160,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.3",
        "ratingCount": "89"
       },
       {
        "productId": "p0232132745376",
        "productName": "【101原創】台灣製．新彈力塑身口袋美型褲(女)共7色",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981889",
          "152981896",
          "152981903"
         ]
        },
        "price": "399.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ofn1B3u7d5SalJsMYHJiDw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0232132745376-item-2196xf3x0740x0740-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/WbHb1FVcqDdMLyye.XOXYg--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0232132745376-item-2196xf3x0740x0740-m.jpg",
        "scSaleRank": "296",
        "scSaleRank7": "22",
        "saleRank": "246",
        "saleRank7": "16",
        "listPrice": "439.0",
        "updateTime": "1499761289",
        "startTime": "1496841883",
        "store": {
         "storeId": "101orginal",
         "storeName": "101原創 旗艦店",
         "isSuperior": "0",
         "ratingAvg": "7.9",
         "ratingPeople": "81"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "101原創★好評再加碼！全館滿$699現折$100",
         "price": 349,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/pricePromo?promotion_id=2190610&sid=101orginal",
         "shortDescription": "滿699元折$100"
        },
        "ads": [],
        "rating": "4.3",
        "ratingCount": "9"
       },
       {
        "productId": "p0144131636243",
        "productName": "PUFII-套裝 細肩荷葉背心+白素T+鬆緊腰七分褲三件式套裝 2色- 0511 現+預 春【CP12684】",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981870",
          "152981872"
         ]
        },
        "price": "750.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/akXZH03fgPixhOzZgj6Ksg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0144131636243-item-9393xf3x0600x0600-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/j6JErSSfHfalbBwbn.J63Q--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0144131636243-item-9393xf3x0600x0600-m.jpg",
        "scSaleRank": "296",
        "scSaleRank7": "88",
        "saleRank": "266",
        "saleRank7": "66",
        "listPrice": "0.0",
        "updateTime": "1499933559",
        "startTime": "1494466178",
        "store": {
         "storeId": "pufii",
         "storeName": "PUFII",
         "isSuperior": "0",
         "ratingAvg": "8.5",
         "ratingPeople": "3664"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "完勝夏裝★限時結帳享5折★現貨售完自動轉追加 (點我看更多)",
         "price": 375,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2191456&sid=pufii",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.3",
        "ratingCount": "40"
       },
       {
        "productId": "p0232132740482",
        "productName": "【101原創】台灣製．經典水洗原色圓領素T恤上衣(女)共8色",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981803",
          "152981804",
          "152981806"
         ]
        },
        "price": "249.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/IloCsVXgq1gWD4.w4slxNw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0232132740482-item-3383xf3x0600x0600-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/IeNs3xZdBL10qKeUuHXEvg--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0232132740482-item-3383xf3x0600x0600-m.jpg",
        "scSaleRank": "389",
        "scSaleRank7": "21",
        "saleRank": "266",
        "saleRank7": "10",
        "listPrice": "274.0",
        "updateTime": "1499761402",
        "startTime": "1496842037",
        "store": {
         "storeId": "101orginal",
         "storeName": "101原創 旗艦店",
         "isSuperior": "0",
         "ratingAvg": "7.9",
         "ratingPeople": "81"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "101原創★好評再加碼！全館滿$699現折$100",
         "price": 216,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/pricePromo?promotion_id=2190610&sid=101orginal",
         "shortDescription": "滿699元折$100"
        },
        "ads": [],
        "rating": "4.7",
        "ratingCount": "13"
       },
       {
        "productId": "p0084130956224",
        "productName": "MIUSTAR 前壓摺鬆緊腰雙口袋小腿微透雪紡寬褲(共1色)【NE1821GW】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981889",
          "152981896",
          "152981897"
         ]
        },
        "price": "398.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/61YXq3LJTlgbHUPVsF040g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084130956224-item-3644xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/lF01Wwsc.1r5K2TkrDUDdA--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084130956224-item-3644xf3x1000x1000-m.jpg",
        "scSaleRank": "286",
        "scSaleRank7": "82",
        "saleRank": "255",
        "saleRank7": "48",
        "listPrice": "598.0",
        "updateTime": "1499753463",
        "startTime": "1493694462",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 199,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.6",
        "ratingCount": "34"
       },
       {
        "productId": "p0084133288539",
        "productName": "MIUSTAR 歐美風平口縮腰棉質連身褲(共2色)【NE2347SZ】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981889",
          "152981905"
         ]
        },
        "price": "550.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Z84MdH5tN5GUPHM1wz0p.Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084133288539-item-7595xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xCS2BvjiqF1C7NPXBqn4Ug--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084133288539-item-7595xf3x1000x1000-m.jpg",
        "scSaleRank": "293",
        "scSaleRank7": "56",
        "saleRank": "246",
        "saleRank7": "69",
        "listPrice": "750.0",
        "updateTime": "1499753860",
        "startTime": "1496031025",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 275,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.7",
        "ratingCount": "16"
       },
       {
        "productId": "p033818971801",
        "productName": "挖背洞洞涼爽內衣*無鋼圈内衣*瑜珈路跑有氧運動內衣-魔法ｅ裳-B011-2",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152982118",
          "152989349",
          "152982124"
         ]
        },
        "price": "390.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/WHa5usP.36hUP34NMW8_2Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033818971801-item-6893xf3x0600x0600-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/HUMZutRQ9.tb5zQ5LRahGA--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p033818971801-item-6893xf3x0600x0600-m.jpg",
        "scSaleRank": "262",
        "scSaleRank7": "65",
        "saleRank": "246",
        "saleRank7": "64",
        "listPrice": "880.0",
        "updateTime": "1499937200",
        "startTime": "1358083804",
        "store": {
         "storeId": "magic_e",
         "storeName": "魔法ｅ裳",
         "isSuperior": "0",
         "ratingAvg": "9.4",
         "ratingPeople": "686"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "任選一件199！",
         "price": 199,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2187758&sid=magic_e",
         "shortDescription": "任選1件$199"
        },
        "ads": [],
        "rating": "4.6",
        "ratingCount": "94"
       },
       {
        "productId": "p0084132157202",
        "productName": "MIUSTAR 氣質女神雙交叉領側開衩雪紡洋裝(共2色)【NE2119PW】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981857",
          "152981859"
         ]
        },
        "price": "590.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/inuNB5sfP.481jKMNzv9Dw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084132157202-item-9738xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/1u4kriU18sY3MvPuWPdI7A--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084132157202-item-9738xf3x1000x1000-m.jpg",
        "scSaleRank": "244",
        "scSaleRank7": "61",
        "saleRank": "262",
        "saleRank7": "59",
        "listPrice": "790.0",
        "updateTime": "1499753481",
        "startTime": "1494903350",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 295,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.2",
        "ratingCount": "29"
       },
       {
        "productId": "p0084134409165",
        "productName": "MIUSTAR 正韓‧甜美雙層荷葉袖棉質洋裝(共5色)【NE2582RE】預購",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981857",
          "152981862"
         ]
        },
        "price": "520.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/wrQOeOXfc1mau57yCEdU5g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084134409165-item-7512xf3x1000x1000-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/RcZxZOkq0BefnzsksKtrwA--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084134409165-item-7512xf3x1000x1000-m.jpg",
        "scSaleRank": "368",
        "scSaleRank7": "62",
        "saleRank": "240",
        "saleRank7": "54",
        "listPrice": "720.0",
        "updateTime": "1498814737",
        "startTime": "1497322187",
        "store": {
         "storeId": "miu-star",
         "storeName": "Miu-Star",
         "isSuperior": "0",
         "ratingAvg": "8.4",
         "ratingPeople": "14380"
        },
        "attributes": [
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "品牌主打!!全店限時5折",
         "price": 260,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2186467&sid=miu-star",
         "shortDescription": "滿1件5折"
        },
        "ads": [],
        "rating": "4.0",
        "ratingCount": "14"
       },
       {
        "productId": "p0462130512749",
        "productName": "LULUS-P拷克褲管牛仔短褲-附皮帶25-29-４色  現+預【04020397】",
        "categoryPath": {
         "categoryId": [
          "0",
          "152981801",
          "152981802",
          "152981889",
          "152981890",
          "152981892"
         ]
        },
        "price": "490.0",
        "largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/vg.j1rm89.NSYqot_Z_2FQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0462130512749-item-3273xf3x0600x0600-m.jpg",
        "smallMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/1UUzqvQKucZcARCTAj3VcA--/YXBwaWQ9eXR3bWFsbDtoPTEzNTtxPTc4O3c9MTM1/http://imgcld.zenfs.com:80/ps_image_prod/item/p0462130512749-item-3273xf3x0600x0600-m.jpg",
        "scSaleRank": "225",
        "scSaleRank7": "54",
        "saleRank": "251",
        "saleRank7": "29",
        "listPrice": "0.0",
        "updateTime": "1498799636",
        "startTime": "1493276238",
        "store": {
         "storeId": "lulus",
         "storeName": "LuLu’s",
         "isSuperior": "0",
         "ratingAvg": "8.3",
         "ratingPeople": "6221"
        },
        "attributes": [
         "ccinstall",
         "cczeroint",
         "cc",
         "cvspay",
         "cvspick"
        ],
        "cityCodes": [],
        "zipCodes": [],
        "productClass": null,
        "productStatus": "Online",
        "promo": {
         "title": "限時下殺69折",
         "price": 339,
         "url": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2190253&sid=lulus",
         "shortDescription": "滿1件69折"
        },
        "ads": [],
        "rating": "4.6",
        "ratingCount": "87"
       }
      ]
     }
    }
   }
  }
 }
}
```