Get a new onboarding stores list in Marketplace

### Table Name
`ecstore.app.get_onboarding_store_intro`

### Parameters
N/A

### Sample Query
`select * from ecstore.app.get_onboarding_store_intro`

### Sample Response
url：http://partner.yql.yahoo.com:4080/v1/public/yql?q=select%20*%20from%20ecstore.app.get_onboarding_store_intro&format=json&callback=cbfunc
```json
{
 "query": {
  "count": 1,
  "created": "2017-07-13T10:20:02Z",
  "lang": "zh-TW",
  "results": {
   "Response": {
    "Status": "ok",
    "Result": {
     "storeIntros": [
      {
       "f_cat_name": "品牌名店",
       "stores": [
        {
         "f_store_id": "hanshin",
         "f_store_name": "漢神百貨",
         "f_banner_color": "DA0B56",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s00-g_cat_store1-f_banner_img-5853869bafb93.png"
        },
        {
         "f_store_id": "amart",
         "f_store_name": "愛買線上購物",
         "f_banner_color": "D4003B",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s00-g_cat_store2-f_banner_img-585386b6ca125.png"
        },
        {
         "f_store_id": "tlw",
         "f_store_name": "特力屋",
         "f_banner_color": "F66209",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s00-g_cat_store3-f_banner_img-585386fcec7b7.png"
        },
        {
         "f_store_id": "watsons",
         "f_store_name": "屈臣氏",
         "f_banner_color": "208E87",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s00-g_cat_store4-f_banner_img-5853873076fb5.png"
        },
        {
         "f_store_id": "cosmed",
         "f_store_name": "康是美",
         "f_banner_color": "E37106",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s00-g_cat_store5-f_banner_img-5853877b9b1a9.png"
        },
        {
         "f_store_id": "prezdollars",
         "f_store_name": "大樂購物中心",
         "f_banner_color": "910F13",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s00-g_cat_store6-f_banner_img-58538818daad4.png"
        }
       ]
      },
      {
       "f_cat_name": "服飾類精選",
       "stores": [
        {
         "f_store_id": "Levi",
         "f_store_name": "Levi’s官方旗艦店",
         "f_banner_color": "06265F",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s01-g_cat_store1-f_banner_img-58538c80c516a.png"
        },
        {
         "f_store_id": "spao",
         "f_store_name": "SPAO官方旗艦店",
         "f_banner_color": "AC1F19",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s01-g_cat_store2-f_banner_img-58538c8d4147b.png"
        },
        {
         "f_store_id": "a+la+sha",
         "f_store_name": "a la sha",
         "f_banner_color": "0A2A66",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s01-g_cat_store3-f_banner_img-58538c9dd7c56.png"
        },
        {
         "f_store_id": "miu-star",
         "f_store_name": "MIUSTAR",
         "f_banner_color": "EE0D5E",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s01-g_cat_store4-f_banner_img-58538d4f0ee9a.png"
        },
        {
         "f_store_id": "jacky5318",
         "f_store_name": "糖罐子",
         "f_banner_color": "978070",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s01-g_cat_store5-f_banner_img-58538d5aab00a.png"
        },
        {
         "f_store_id": "orangebear168",
         "f_store_name": "OrangeBear中大尺碼",
         "f_banner_color": "000000",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s01-g_cat_store6-f_banner_img-58538d6534656.png"
        },
        {
         "f_store_id": "blueway",
         "f_store_name": "BLUE WAY",
         "f_banner_color": "004077",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s01-g_cat_store7-f_banner_img-58538d6eea49d.png"
        },
        {
         "f_store_id": "justkid",
         "f_store_name": "KID",
         "f_banner_color": "000000",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s01-g_cat_store8-f_banner_img-58538d7e71014.png"
        },
        {
         "f_store_id": "sh",
         "f_store_name": "SCOTTISH HOUSE",
         "f_banner_color": "D81825",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s01-g_cat_store9-f_banner_img-58589926a56d8.png"
        }
       ]
      },
      {
       "f_cat_name": "美妝類精選",
       "stores": [
        {
         "f_store_id": "lrp",
         "f_store_name": "理膚寶水官方旗艦店",
         "f_banner_color": "2382C9",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s02-g_cat_store1-f_banner_img-58538f2446e29.png"
        },
        {
         "f_store_id": "maybelline-tw",
         "f_store_name": "媚比琳官方旗艦店",
         "f_banner_color": "000000",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s02-g_cat_store2-f_banner_img-58538f3237e0a.png"
        },
        {
         "f_store_id": "loreal-paris",
         "f_store_name": "LOREAL PARIS巴黎萊雅旗艦店",
         "f_banner_color": "000000",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s02-g_cat_store3-f_banner_img-58538f3d04948.png"
        },
        {
         "f_store_id": "s3",
         "f_store_name": "小三美日",
         "f_banner_color": "E34A73",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s02-g_cat_store4-f_banner_img-58538f49812a0.png"
        },
        {
         "f_store_id": "86shops",
         "f_store_name": "86小舖",
         "f_banner_color": "FF7CA4",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s02-g_cat_store5-f_banner_img-58538f5634a53.png"
        }
       ]
      },
      {
       "f_cat_name": "鞋包/精品/配飾類精選",
       "stores": [
        {
         "f_store_id": "timberland",
         "f_store_name": "Timberland",
         "f_banner_color": "000000",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s03-g_cat_store1-f_banner_img-5853920372991.png"
        },
        {
         "f_store_id": "fossil",
         "f_store_name": "FOSSIL",
         "f_banner_color": "000000",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s03-g_cat_store2-f_banner_img-5853920b43e8b.png"
        },
        {
         "f_store_id": "chowtaifook",
         "f_store_name": "周大福珠寶",
         "f_banner_color": "97002E",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s03-g_cat_store3-f_banner_img-58539215183ac.png"
        },
        {
         "f_store_id": "familyshoes",
         "f_store_name": "鞋全家福購物網",
         "f_banner_color": "BF0000",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s03-g_cat_store4-f_banner_img-5853921fc6fc9.png"
        },
        {
         "f_store_id": "sky_blue",
         "f_store_name": "天藍小舖",
         "f_banner_color": "2D61AB",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s03-g_cat_store5-f_banner_img-5853922b18c29.png"
        }
       ]
      },
      {
       "f_cat_name": "媽咪寶貝類精選",
       "stores": [
        {
         "f_store_id": "hallmarkbabies",
         "f_store_name": "Hallmark Babies",
         "f_banner_color": "C2B602",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s04-g_cat_store1-f_banner_img-58539324412f8.png"
        },
        {
         "f_store_id": "mamypoko",
         "f_store_name": "滿意寶寶Mamypoko",
         "f_banner_color": "003D94",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s04-g_cat_store2-f_banner_img-58539331dc0e2.png"
        },
        {
         "f_store_id": "rearhouse",
         "f_store_name": "麗兒采家",
         "f_banner_color": "1BA695",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s04-g_cat_store3-f_banner_img-5853933ff14f0.png"
        },
        {
         "f_store_id": "bodeng",
         "f_store_name": "慕之恬廊媽媽好棒棒",
         "f_banner_color": "132F90",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s04-g_cat_store4-f_banner_img-5853934eae624.png"
        },
        {
         "f_store_id": "eding",
         "f_store_name": "小丁婦幼兒童百貨館",
         "f_banner_color": "B6282A",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s04-g_cat_store5-f_banner_img-5853935a9f0f6.png"
        },
        {
         "f_store_id": "mombabyfun",
         "f_store_name": "Mombabyfun歐美進口",
         "f_banner_color": "90C7ED",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s04-g_cat_store6-f_banner_img-58539370ef05e.png"
        }
       ]
      },
      {
       "f_cat_name": "電腦/週邊類精選",
       "stores": [
        {
         "f_store_id": "eclife",
         "f_store_name": "良興EcLife 購物網",
         "f_banner_color": "0080CC",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s05-g_cat_store1-f_banner_img-585394f0442a9.png"
        },
        {
         "f_store_id": "sanjing3c",
         "f_store_name": "三井3C",
         "f_banner_color": "3BA5DE",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s05-g_cat_store2-f_banner_img-585394fa8e859.png"
        },
        {
         "f_store_id": "honyu3c",
         "f_store_name": "彩虹3C",
         "f_banner_color": "EA5515",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s05-g_cat_store3-f_banner_img-5853950bd9b11.png"
        },
        {
         "f_store_id": "cashboss66",
         "f_store_name": "紐頓e世界",
         "f_banner_color": "6593C3",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s05-g_cat_store4-f_banner_img-5853951b211c4.png"
        },
        {
         "f_store_id": "pcp",
         "f_store_name": "PC PARTY.",
         "f_banner_color": "000000",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s05-g_cat_store5-f_banner_img-5853952e4bb97.png"
        },
        {
         "f_store_id": "buy3c",
         "f_store_name": "Buy3c奇展",
         "f_banner_color": "AB0000",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s05-g_cat_store6-f_banner_img-585395513f0bc.png"
        }
       ]
      },
      {
       "f_cat_name": "家電/視聽類精選",
       "stores": [
        {
         "f_store_id": "besttaiwan",
         "f_store_name": "倍適得電器",
         "f_banner_color": "E60012",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s06-g_cat_store1-f_banner_img-5853962055e64.png"
        },
        {
         "f_store_id": "unc",
         "f_store_name": "上新聯晴3C家電",
         "f_banner_color": "DB4D35",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s06-g_cat_store2-f_banner_img-5853962a9f701.png"
        },
        {
         "f_store_id": "leho",
         "f_store_name": "TreeMall",
         "f_banner_color": "46B035",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s06-g_cat_store3-f_banner_img-58539633445b4.png"
        },
        {
         "f_store_id": "yk01",
         "f_store_name": "雅光電器商城",
         "f_banner_color": "004797",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s06-g_cat_store4-f_banner_img-5853964aef6ec.png"
        },
        {
         "f_store_id": "irobot",
         "f_store_name": "IROBOT專業家電生活館",
         "f_banner_color": "000052",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s06-g_cat_store5-f_banner_img-58539654381c0.png"
        },
        {
         "f_store_id": "cleanstation03",
         "f_store_name": "克立淨",
         "f_banner_color": "6CB329",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s06-g_cat_store6-f_banner_img-5853965d1f745.png"
        }
       ]
      },
      {
       "f_cat_name": "相機/手機/玩具類推薦",
       "stores": [
        {
         "f_store_id": "senao",
         "f_store_name": "神腦線上",
         "f_banner_color": "00579A",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s07-g_cat_store1-f_banner_img-5853a238ac788.png"
        },
        {
         "f_store_id": "funbox",
         "f_store_name": "funbox麗嬰國際玩具",
         "f_banner_color": "E82113",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s07-g_cat_store2-f_banner_img-5853a2558218a.png"
        },
        {
         "f_store_id": "toysrus",
         "f_store_name": "玩具”反”斗城",
         "f_banner_color": "235EB0",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s07-g_cat_store3-f_banner_img-5853a26cb4e32.png"
        },
        {
         "f_store_id": "dcking",
         "f_store_name": "camera COST",
         "f_banner_color": "AA2521",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s07-g_cat_store4-f_banner_img-5853a275e32d8.png"
        },
        {
         "f_store_id": "dpowers",
         "f_store_name": "德寶光學數位",
         "f_banner_color": "000000",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s07-g_cat_store5-f_banner_img-5853a2ad53c51.png"
        }
       ]
      },
      {
       "f_cat_name": "美食/纖體/保健類精選",
       "stores": [
        {
         "f_store_id": "hilife",
         "f_store_name": "萊爾富超商",
         "f_banner_color": "E6212A",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s08-g_cat_store1-f_banner_img-58588e67ad03f.png"
        },
        {
         "f_store_id": "ycyf",
         "f_store_name": "南門市場億長御坊",
         "f_banner_color": "E95178",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s08-g_cat_store2-f_banner_img-58588e7546c2e.png"
        },
        {
         "f_store_id": "kuaiche",
         "f_store_name": "快車肉乾",
         "f_banner_color": "910000",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s08-g_cat_store3-f_banner_img-58588e96275b0.png"
        },
        {
         "f_store_id": "wumama",
         "f_store_name": "果貿吳媽家",
         "f_banner_color": "41210F",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s08-g_cat_store4-f_banner_img-58588ea464321.png"
        },
        {
         "f_store_id": "tfeshop",
         "f_store_name": "楓康超市網購店",
         "f_banner_color": "015B1E",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s08-g_cat_store5-f_banner_img-58588eb2a189a.png"
        }
       ]
      },
      {
       "f_cat_name": "醫療/日用品/寵物類精選",
       "stores": [
        {
         "f_store_id": "durex",
         "f_store_name": "Durex官方旗艦店",
         "f_banner_color": "1E2960",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s09-g_cat_store1-f_banner_img-585894c733523.png"
        },
        {
         "f_store_id": "pgshop",
         "f_store_name": "P&G寶僑旗艦店",
         "f_banner_color": "374585",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s09-g_cat_store2-f_banner_img-585894d1a2a37.png"
        },
        {
         "f_store_id": "kao-taiwan",
         "f_store_name": "花王旗艦館",
         "f_banner_color": "0BA29B",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s09-g_cat_store3-f_banner_img-585894dce5586.png"
        },
        {
         "f_store_id": "104pet",
         "f_store_name": "寵物王國倉儲量販",
         "f_banner_color": "AE9155",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s09-g_cat_store4-f_banner_img-585894e64f987.png"
        },
        {
         "f_store_id": "medfirst",
         "f_store_name": "杏一健康 生活館",
         "f_banner_color": "1AA39D",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s09-g_cat_store5-f_banner_img-585894efed603.png"
        },
        {
         "f_store_id": "wang_amy",
         "f_store_name": "Wang寵物精品美容",
         "f_banner_color": "DA6801",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s09-g_cat_store6-f_banner_img-5858950207a6e.png"
        }
       ]
      },
      {
       "f_cat_name": "居家/寢具/家具類精選",
       "stores": [
        {
         "f_store_id": "hola",
         "f_store_name": "HOLA",
         "f_banner_color": "8F5C0F",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s10-g_cat_store1-f_banner_img-585897499d9df.png"
        },
        {
         "f_store_id": "daiso",
         "f_store_name": "DAISO大創線上購物",
         "f_banner_color": "C9101B",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s10-g_cat_store2-f_banner_img-585897514b03f.png"
        },
        {
         "f_store_id": "komonoya168",
         "f_store_name": "小禮堂-雅虎店",
         "f_banner_color": "D61D19",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s10-g_cat_store3-f_banner_img-58589761aae38.png"
        },
        {
         "f_store_id": "cozy97",
         "f_store_name": "完美主義居家生活館",
         "f_banner_color": "0C6667",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s10-g_cat_store4-f_banner_img-585897866bfef.png"
        },
        {
         "f_store_id": "hd",
         "f_store_name": "H&D 東稻家居",
         "f_banner_color": "000000",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s10-g_cat_store5-f_banner_img-58589791857d7.png"
        },
        {
         "f_store_id": "s.living",
         "f_store_name": "翔仔居家",
         "f_banner_color": "556A85",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s10-g_cat_store6-f_banner_img-5858979c96456.png"
        }
       ]
      },
      {
       "f_cat_name": "運動/戶外/交通精選",
       "stores": [
        {
         "f_store_id": "metroasis",
         "f_store_name": "城市綠洲單車戶外生活",
         "f_banner_color": "033203",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s11-g_cat_store1-f_banner_img-5853be467e80a.png"
        },
        {
         "f_store_id": "aplussportsshop",
         "f_store_name": "A+ sports shop",
         "f_banner_color": "000000",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s11-g_cat_store2-f_banner_img-5853be4d6d419.png"
        },
        {
         "f_store_id": "pump306",
         "f_store_name": "pump306",
         "f_banner_color": "AE000A",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s11-g_cat_store3-f_banner_img-5853be560d31e.png"
        },
        {
         "f_store_id": "polarstar",
         "f_store_name": "桃源戶外登山用品店",
         "f_banner_color": "FC4524",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s11-g_cat_store4-f_banner_img-5853be6235119.png"
        },
        {
         "f_store_id": "tai-yi-ymt",
         "f_store_name": "YAMAHA山葉機車台益",
         "f_banner_color": "E40A1D",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s11-g_cat_store5-f_banner_img-5853be6cd67cb.png"
        },
        {
         "f_store_id": "ipass",
         "f_store_name": "iPass一卡通",
         "f_banner_color": "8ABC44",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s11-g_cat_store6-f_banner_img-5853be783d0e4.png"
        }
       ]
      },
      {
       "f_cat_name": "餐券/娛樂/旅遊精選",
       "stores": [
        {
         "f_store_id": "leofoo",
         "f_store_name": "六福旅遊集團 Leofoo",
         "f_banner_color": "C0173A",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s12-g_cat_store1-f_banner_img-585899756dfb1.png"
        },
        {
         "f_store_id": "jphhotel",
         "f_store_name": "劍湖山王子大飯店",
         "f_banner_color": "8F97C8",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s12-g_cat_store2-f_banner_img-5858998238993.png"
        },
        {
         "f_store_id": "dante",
         "f_store_name": "丹堤咖啡食品",
         "f_banner_color": "075332",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s12-g_cat_store3-f_banner_img-5858999aceb55.png"
        },
        {
         "f_store_id": "edaskylarkhotel",
         "f_store_name": "義大天悅飯店",
         "f_banner_color": "BD8A39",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s12-g_cat_store4-f_banner_img-585899a8f2c15.png"
        },
        {
         "f_store_id": "ticketgo",
         "f_store_name": "TicketGo",
         "f_banner_color": "E62E5D",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s12-g_cat_store5-f_banner_img-585899f6ba4f4.png"
        },
        {
         "f_store_id": "twhanlintea",
         "f_store_name": "翰林茶館",
         "f_banner_color": "424E1D",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s12-g_cat_store6-f_banner_img-58589a02a4559.png"
        }
       ]
      },
      {
       "f_cat_name": "圖書/文具/影音精選",
       "stores": [
        {
         "f_store_id": "taaze",
         "f_store_name": "TAAZE 讀冊生活書店",
         "f_banner_color": "DF0575",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s13-g_cat_store1-f_banner_img-58589b404ab35.png"
        },
        {
         "f_store_id": "dks",
         "f_store_name": "金石堂網路書店",
         "f_banner_color": "B02734",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s13-g_cat_store2-f_banner_img-58589b571d819.png"
        },
        {
         "f_store_id": "cite",
         "f_store_name": "城邦讀書花園",
         "f_banner_color": "CAB72A",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s13-g_cat_store3-f_banner_img-58589b71b404b.png"
        },
        {
         "f_store_id": "yc8899",
         "f_store_name": "永昌文具用品有限公司",
         "f_banner_color": "329300",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s13-g_cat_store4-f_banner_img-58589b8ce0cb0.png"
        },
        {
         "f_store_id": "akama",
         "f_store_name": "小麥老師樂器館",
         "f_banner_color": "300F12",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s13-g_cat_store5-f_banner_img-58589b994c0ca.png"
        },
        {
         "f_store_id": "mackids",
         "f_store_name": "麥克兒童外文書店",
         "f_banner_color": "224098",
         "f_banner_img": "https://s.yimg.com/vd/ec-material/mall_tw_storeapp_prod/s13-g_cat_store6-f_banner_img-58589baa9a955.png"
        }
       ]
      }
     ]
    }
   }
  }
 }
}
```