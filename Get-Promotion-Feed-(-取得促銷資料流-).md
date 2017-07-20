### Usage
Get discount promotions and e-coupon activities 

### Table name
`ecstore.feed.get_feed`

### Parameters 

| Key             | Type    | Required | Description                                                                      | Example                                                            |
|-----------------|---------|----------|----------------------------------------------------------------------------------|--------------------------------------------------------------------|
| feedType        | string  | false    | type of feed (recommended stores / favorite stores)                              | `‘FAVORITE’, ‘RECOMMENDED’`                                        |
| offset          | string  | false    | offset (from api response nextOffset)                                            | `‘20’`                                                             |
| count           | integer | false    | number of items to retrieve                                                      | `‘20’`                                                             |
| contentTypes    | string  | false    | types of feed items you wish to receive                                          | `‘NEW_PRODUCTS,PROMOTION,ECOUPON,POINTS_EVENT,TRENDING_PRODUCTS’`  |
| sortBy          | string  | false    | sort by column startTime(default),endTime,createdTime,updatedTime,promotionValue | `‘promotionValue’`                                                 |
| sortOrder       | string  | false    | sort order (desc/asc) (default to desc)                                          | `asc`                                                              |

### Sample Query
```yql
select * from ecstore.feed.get_feed WHERE feedType="RECOMMENDED"
```

### Sample response
url : https://partner.yql.yahoo.com/v1/public/yql?q=%20SELECT%20*%20FROM%20ecstore.feed.get_feed%20WHERE%20feedType%3D%22RECOMMENDED%22&format=json
```json
{
	"query": {
		"count": 1,
		"created": "2017-07-17T08:33:45Z",
		"lang": "en-US",
		"results": {
			"Response": {
				"Status": "ok",
				"Result": {
					"totalItems": 232,
					"nextOffset": "20",
					"recommendedModel": "prism_seller_follow",
					"stores": [{
						"storeId": "klu",
						"storeName": "Kelly Love",
						"shortcutName": "凱莉愛內衣",
						"isOpen": 1,
						"shortDescription": "輕鬆微調術~機能內在美",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/nmyqMJWzcz.al.I6yhOD4Q--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/klu-psBanner-8630xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/LJzsx3lqfxRJ9iEx6kg9XA--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/klu-psBanner-8630xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/f/i/tw/mall/yps/m_shortcut_05.png",
						"announcement": null,
						"openDate": 1382408704,
						"isSuperior": 0,
						"collectionCount": 12327,
						"storeDisplayInfo": {
							"showAnnouncement": 0,
							"showStoreFAQ": 1,
							"showProductQandA": 1,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "createtime",
							"searchBrowseMode": "image",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "createtime"
						},
						"storeEvaluation": {
							"shippingVelocity": "2.0",
							"replyVelocity": "0.5",
							"shortRate": "0.1"
						},
						"ratingScore": {
							"ratingAverage": 9.5,
							"quality": 9.5,
							"service": 9.6,
							"deliver": 9.5
						},
						"pageView": 18555
					}, {
						"storeId": "edome",
						"storeName": "eDome相機總匯",
						"shortcutName": "eDome相機總匯",
						"isOpen": 1,
						"shortDescription": "有感於消費者對虛擬通路市場購買商品的需求日益擴增，自2002年開始決定以eDOME相機總匯建置專屬的照相器材購物專區，期使能提供更多元的服務，滿足消費者的需求。",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/v24uhqr0K5wW3MghSgY.yg--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/edome-psBanner-1270xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/8yfWQs.7atyxUU4W6JglQQ--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/edome-psBanner-1270xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/XrDKSukh62nJKaidlTFGpQ--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/edome-mthumb-8751xf3x0144x0144_m.jpg",
						"announcement": "營業時間為週一至週五9:30到晚上6:00，國定假日沒有營業。客服專線04-24724586\n\n國民旅遊卡及外籍人士退稅特約商店。\n\n電子折價券於活動結束後35天發送至「我的帳戶」→「電子折價券清單」，發送電子折價券生效時，YAHOO會寄MAIL通知。",
						"openDate": 1236096000,
						"isSuperior": 0,
						"collectionCount": 8131,
						"storeDisplayInfo": {
							"showAnnouncement": 1,
							"showStoreFAQ": 1,
							"showProductQandA": 1,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "createtime",
							"searchBrowseMode": "both",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "sc_salerank"
						},
						"storeEvaluation": {
							"shippingVelocity": "0.8",
							"replyVelocity": "1.1",
							"shortRate": "0.5"
						},
						"ratingScore": {
							"ratingAverage": 9.8,
							"quality": 9.7,
							"service": 9.8,
							"deliver": 9.8
						},
						"pageView": 20426
					}, {
						"storeId": "hl.jordenyah",
						"storeName": "HL中大尺碼",
						"shortcutName": "HL中大尺碼",
						"isOpen": 1,
						"shortDescription": "【HL超大尺碼】從1993年成立以來，設立了多個門市來服務尺寸過大購衣不易的女性消費群多年努力開發與經營下，已通過流行服飾市場嚴格考驗成為超大尺碼時尚流行先驅~",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/8nCP.oueeqk2z5OmP_MaiQ--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/hl.jordenyah-psBanner-1271xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/T8PNfSre60FLtKArDf6_7w--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/hl.jordenyah-psBanner-1271xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/NY5o1nKpz0bUqikR25lvWQ--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/hl.jordenyah-mthumb-2074xf3x0144x0144_m.jpg",
						"announcement": null,
						"openDate": 1238561496,
						"isSuperior": 0,
						"collectionCount": 7635,
						"storeDisplayInfo": {
							"showAnnouncement": 0,
							"showStoreFAQ": 0,
							"showProductQandA": 1,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "createtime",
							"searchBrowseMode": "image",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "createtime"
						},
						"storeEvaluation": {
							"shippingVelocity": "3.3",
							"replyVelocity": "0.6",
							"shortRate": "0.0"
						},
						"ratingScore": {
							"ratingAverage": 9.2,
							"quality": 9.2,
							"service": 9.4,
							"deliver": 9.1
						},
						"pageView": 46962
					}, {
						"storeId": "50cutoff",
						"storeName": "50％ OFF SHOP",
						"shortcutName": "50OFF",
						"isOpen": 1,
						"shortDescription": "【50% OFF SHOP】全館商品絕對市價 50% OFF\n每個人心中帽子的關鍵字 每月刊登高達百款新品.掌握流行最快速.CP值最高最好的選擇!",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/4Nt1_beb.qv.ULjlBD6rmw--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/50cutoff-psBanner-2758xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/cJMK5TizE77c2cdwyrsZgQ--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/50cutoff-psBanner-2758xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/4mohDtjMKEqizskEUb2AOw--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/50cutoff-mthumb-8519xf3x0144x0144_m.jpg",
						"announcement": "【50% OFF SHOP】全館商品絕對市價 50% OFF。\n★急單、有時間限制及喜歡給低分的水水與大大們千萬別下標★\n★因離全家及7-11非常遠，故收取之運費較高(別再問小幫手這問題了)★\n★7-11及全家寄送有材積問題故超過1600元以上訂單及鞋子＆包包超過2雙請選擇宅配★\n★能配法律規定再下標，已經很便宜了，別再GGYY★\n★全館預售20天+少量現貨★",
						"openDate": 1403850517,
						"isSuperior": 0,
						"collectionCount": 26486,
						"storeDisplayInfo": {
							"showAnnouncement": 1,
							"showStoreFAQ": 0,
							"showProductQandA": 0,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "sc_salerank",
							"searchBrowseMode": "image",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "sc_salerank"
						},
						"storeEvaluation": {
							"shippingVelocity": "12.5",
							"replyVelocity": "0.9",
							"shortRate": "15.2"
						},
						"ratingScore": {
							"ratingAverage": 8.1,
							"quality": 8.3,
							"service": 8.6,
							"deliver": 7.6
						},
						"pageView": 20321
					}, {
						"storeId": "spao",
						"storeName": "SPAO 官方旗艦店",
						"shortcutName": "SPAO",
						"isOpen": 1,
						"shortDescription": "SPAO在台官方直營商城。韓國最大時裝集團衣戀旗下品牌，其適合亞洲人體型、膚色、氣質的款式與豐富色彩選擇及合理價格，使SPAO迅速成為全球化的快時尚品牌。",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/BjprmWp5dyy39CBf4tLmRg--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/spao-psBanner-9756xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/6G5MsurbEo57qx1zGunjGQ--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/spao-psBanner-9756xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/4oqrnzvMVMH27DFZ_tyJIA--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/spao-mthumb-7817xf3x0144x0144_m.jpg",
						"announcement": null,
						"openDate": 1474619686,
						"isSuperior": 0,
						"collectionCount": 23834,
						"storeDisplayInfo": {
							"showAnnouncement": 0,
							"showStoreFAQ": 1,
							"showProductQandA": 0,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "createtime",
							"searchBrowseMode": "image",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "createtime"
						},
						"storeEvaluation": {
							"shippingVelocity": "1.7",
							"replyVelocity": "1.7",
							"shortRate": "0.0"
						},
						"ratingScore": {
							"ratingAverage": 9.1,
							"quality": 9.2,
							"service": 9.1,
							"deliver": 9.2
						},
						"pageView": 70937
					}, {
						"storeId": "modaq",
						"storeName": "MODA.Q中大尺碼女裝",
						"shortcutName": "MODAQ大尺碼女裝",
						"isOpen": 1,
						"shortDescription": "《MoDa.Q中大尺碼女裝奇摩商城》客服電話：０２－８６６５５０２２\n門市客服電話：０２－２９１０-９０９０(一般門市銷售，無法處理網路問題)",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/xBHecSs55EH55I8Gou36Kw--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/modaq-psBanner-1857xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/OvIQTzs1kmsvs8DawhMTuw--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/modaq-psBanner-1857xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/b88Tui_D9vRgoTB27G8zoQ--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/modaq-mthumb-2518xf3x0144x0144_m.jpg",
						"announcement": "《MoDa.Q中大尺碼女裝》\r\n\r\n網購客服電話：０２－８６６５５-０２２(專門處理網路訂購訂單，退換貨相關事宜)\r\n門市客服電話：０２－２９１０-９０９０(一般門市銷售，無法處理網路問題)\r\n工廠直營專業大尺碼女裝，讓妳輕鬆買到優質大尺碼女裝喔！",
						"openDate": 1378279682,
						"isSuperior": 0,
						"collectionCount": 10208,
						"storeDisplayInfo": {
							"showAnnouncement": 1,
							"showStoreFAQ": 1,
							"showProductQandA": 1,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "createtime",
							"searchBrowseMode": "image",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "createtime"
						},
						"storeEvaluation": {
							"shippingVelocity": "1.1",
							"replyVelocity": "0.5",
							"shortRate": "5.0"
						},
						"ratingScore": {
							"ratingAverage": 9.4,
							"quality": 9.1,
							"service": 9.4,
							"deliver": 9.5
						},
						"pageView": 14613
					}, {
						"storeId": "allyoung",
						"storeName": "Swissvita 薇佳旗艦店",
						"shortcutName": "Swissvita薇佳旗鑑店",
						"isOpen": 1,
						"shortDescription": "Swissvita薇佳 微整型保養品專家 - 簡單 安全 有效\n由薇佳生醫實驗室與法國頂尖團隊合作，專注尖端保養品研發，強化修護肌膚，為保養注入全新概念。",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/u4jfBIvsx2onDH9dVUiY9g--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/allyoung-psBanner-2698xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/eyY2lqo1zZBONNQuja73RA--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/allyoung-psBanner-2698xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/cpa539Zl4O.ixbYPXqYtLQ--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/allyoung-mthumb-9237xf3x0144x0144_m.jpg",
						"announcement": "Swissvita 薇佳官方旗艦店 微整型保養品專家 - 簡單 安全 有效 由薇佳生醫實驗室與法國頂尖團隊合作，專注尖端保養品研發，強化修護肌膚，為保養注入全新概念。\n\n7/6-8/2 熱銷活動進行中！單品第2件5折！\n\n客服電話：0800-300-003，週一至週五9:00-17:00\n客服信箱：service@allyoung.com.tw\n\nSwissvita 薇佳旗艦店用心呵護您的美麗",
						"openDate": 1229875200,
						"isSuperior": 1,
						"collectionCount": 19239,
						"storeDisplayInfo": {
							"showAnnouncement": 1,
							"showStoreFAQ": 1,
							"showProductQandA": 1,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "sc_salerank",
							"searchBrowseMode": "both",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "sc_salerank"
						},
						"storeEvaluation": {
							"shippingVelocity": "1.5",
							"replyVelocity": "0",
							"shortRate": "0.7"
						},
						"ratingScore": {
							"ratingAverage": 9.5,
							"quality": 9.5,
							"service": 9.5,
							"deliver": 9.5
						},
						"pageView": 5240
					}, {
						"storeId": "amart",
						"storeName": "愛買線上購物",
						"shortcutName": "愛買線上購物",
						"isOpen": 1,
						"shortDescription": "上午10:00前下單，最快常溫9小時到貨(北北基桃) 訂單成立恕不接受修改地址，若有需求請取消訂單再下單。大家電請見免費安裝/配送區域說明。恕無法指定到貨時間。",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/mGFPXyU3LZKcQSqzvL3tEg--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/amart-psBanner-7773xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/ds9BB4EngB5.p9eKQm19dg--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/amart-psBanner-7773xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/Am7QVeYt9g.HONPmuJ9Jdg--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/amart-mthumb-1081xf3x0144x0144_m.jpg",
						"announcement": null,
						"openDate": 1437717611,
						"isSuperior": 0,
						"collectionCount": 72384,
						"storeDisplayInfo": {
							"showAnnouncement": 0,
							"showStoreFAQ": 1,
							"showProductQandA": 1,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "sc_salerank",
							"searchBrowseMode": "image",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "sc_salerank"
						},
						"storeEvaluation": {
							"shippingVelocity": "0.7",
							"replyVelocity": "0.6",
							"shortRate": "0.5"
						},
						"ratingScore": {
							"ratingAverage": 9.2,
							"quality": 9.3,
							"service": 9.2,
							"deliver": 9.3
						},
						"pageView": 335815
					}, {
						"storeId": "ebuy2010",
						"storeName": "ebuy衣百日系",
						"shortcutName": "衣百日系",
						"isOpen": 1,
						"shortDescription": "簡單、舒服有質感是我們秉持的原則~~版型、設計感都是我們挑選的主因，不論是中尺碼、中大尺碼，我們希望能提供您有質感又高貴不貴的商品。",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/nh33epnM1sXYhtFMiU0qSw--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/ebuy2010-psBanner-0688xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/D8X5qZhFhXW8orfxxlSX0g--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/ebuy2010-psBanner-0688xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/8ICxrrOQ3ejIQ.GVJmrkvQ--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/ebuy2010-mthumb-3088xf3x0144x0144_m.jpg",
						"announcement": "★因超商取貨有限制材積大小,購買四件以上商品請務必選用宅配。如7-11、全家超材或因門市關轉驗退，將不重新出貨!!\n\n★部分退貨造成訂單不符合【滿額免運或折扣】需補匯款差額才會退款!請留意!\n(系統無法從退款金額扣除價差或折抵下次購物)\n\n★超商物流處理時間約3-5天，急件訂單請選擇宅配!!\n\n★請務必謹慎行使退貨權利，因個人因素退貨達三次，即加入黑名單不再出貨!!",
						"openDate": 1271387986,
						"isSuperior": 0,
						"collectionCount": 16053,
						"storeDisplayInfo": {
							"showAnnouncement": 1,
							"showStoreFAQ": 0,
							"showProductQandA": 0,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "sc_salerank",
							"searchBrowseMode": "both",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "sc_salerank"
						},
						"storeEvaluation": {
							"shippingVelocity": "3.8",
							"replyVelocity": "0.6",
							"shortRate": "0.2"
						},
						"ratingScore": {
							"ratingAverage": 9,
							"quality": 8.9,
							"service": 9.1,
							"deliver": 9.2
						},
						"pageView": 22005
					}, {
						"storeId": "ringbear",
						"storeName": "眼圈熊S-7L大小尺碼衣褲專賣",
						"shortcutName": "眼圈熊",
						"isOpen": 1,
						"shortDescription": "S-7L全方位服務－提供「小」美人、「中」美人、「大」美人一個舒適又貼心的購物環境，來這裡讓自己變得更美麗！  \nLineID：ringbear.tw",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/UGJIWL7iAbhndUl1dJQVPg--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/ringbear-psBanner-7222xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/bFjJ0ZmBADYlb9_aG0HuRQ--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/ringbear-psBanner-7222xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/VDTVoxiPK8HoReZPFZh61w--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/ringbear-mthumb-0256xf3x0144x0144_m.jpg",
						"announcement": null,
						"openDate": 1225123200,
						"isSuperior": 0,
						"collectionCount": 33963,
						"storeDisplayInfo": {
							"showAnnouncement": 0,
							"showStoreFAQ": 1,
							"showProductQandA": 1,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "sc_salerank",
							"searchBrowseMode": "image",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "sc_salerank"
						},
						"storeEvaluation": {
							"shippingVelocity": "1.5",
							"replyVelocity": "0.7",
							"shortRate": "0.6"
						},
						"ratingScore": {
							"ratingAverage": 9.3,
							"quality": 9.1,
							"service": 9.3,
							"deliver": 9.5
						},
						"pageView": 87487
					}, {
						"storeId": "blueway",
						"storeName": "BLUE WAY 品牌旗艦館",
						"shortcutName": "BLUEWAY",
						"isOpen": 1,
						"shortDescription": "►全館免運◄在BLUE WAY靛藍的世界中，透過不同程度的研磨水洗，產生千萬種變化，每一種『BLUE』都有它獨特的味道，『每個人都是這世界上獨一無二的』的特性。",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/AvU18X2DKy3LpANJKX7YLg--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/blueway-psBanner-8964xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/He.5vHImKhm4ZzJvodJBgA--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/blueway-psBanner-8964xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/DGBiayfxePzyB0CPJFYNvA--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/blueway-mthumb-9038xf3x0144x0144_m.jpg",
						"announcement": null,
						"openDate": 1388995947,
						"isSuperior": 0,
						"collectionCount": 6761,
						"storeDisplayInfo": {
							"showAnnouncement": 0,
							"showStoreFAQ": 0,
							"showProductQandA": 0,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "sc_salerank",
							"searchBrowseMode": "image",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "sc_salerank"
						},
						"storeEvaluation": {
							"shippingVelocity": "2.1",
							"replyVelocity": "0.8",
							"shortRate": "0.7"
						},
						"ratingScore": {
							"ratingAverage": 9.3,
							"quality": 9.6,
							"service": 9.5,
							"deliver": 9
						},
						"pageView": 24502
					}, {
						"storeId": "funs1688",
						"storeName": "芳子時尚",
						"shortcutName": "芳子時尚",
						"isOpen": 1,
						"shortDescription": "銷售第一名的顯瘦耐米褲唯一網路通路商店，彷彿量身打造的舒適彈力以及每季新款的獨特性是funsgirl的品牌理念，願水水們於輕韓時尚中，輕鬆享受穿搭樂趣。",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/oMXgJHcn7.QoookHDQjHbw--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/funs1688-psBanner-1830xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/R8RV9TOovy.O_GueYBYl8Q--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/funs1688-psBanner-1830xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/RRhRVhI_XY8aWxF64lNlEQ--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/funs1688-mthumb-5475xf3x0144x0144_m.jpg",
						"announcement": "★採現貨+預購方式，可接受等待再訂購唷☆ \r\n\r\n★因處理上太複雜，請勿使用線上換貨單，換貨問題請依照出貨單背面指示或直接來電喔\r\n\r\n★超級商城系統無合併訂單功能，請下同張訂單以節省運費\r\n\r\n★訂單退貨，金額若未達免運標準，需補60元郵資!否則無法退貨!",
						"openDate": 1269332336,
						"isSuperior": 0,
						"collectionCount": 35675,
						"storeDisplayInfo": {
							"showAnnouncement": 1,
							"showStoreFAQ": 0,
							"showProductQandA": 0,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "sc_salerank",
							"searchBrowseMode": "image",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "sc_salerank"
						},
						"storeEvaluation": {
							"shippingVelocity": "3.2",
							"replyVelocity": "0.8",
							"shortRate": "1.4"
						},
						"ratingScore": {
							"ratingAverage": 9.3,
							"quality": 9.3,
							"service": 9.3,
							"deliver": 9.2
						},
						"pageView": 15752
					}, {
						"storeId": "mamamiya",
						"storeName": "米妮希望屋 (Mini Wish)",
						"shortcutName": "米妮希望屋",
						"isOpen": 1,
						"shortDescription": "米妮希望屋(MINI WISH)，合法稅籍登記商家‧專營童裝/幼兒玩具/日韓雜物.快速方便24小時購物車自動結帳系統‧提供ATM匯款、線上信用卡刷卡結帳",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/I..CmFLGpVqdsSe84DyHxQ--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/mamamiya-psBanner-5492xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/bXGfQVp1qSBAcLBhkidP4w--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/mamamiya-psBanner-5492xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/lLUqS4dn0z0dsaAbsZ88Lw--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/mamamiya-mthumb-8654xf3x0144x0144_m.jpg",
						"announcement": "★米妮希望屋★ \n不定期推出當季新品~請買家密切注意唷!!\n賣場推出滿額免運優惠驚喜喔! \n滿額送好禮、加購活動及會員專屬優惠...不定期推出優惠方案，買家如對超級商城有操作上的疑問，請使用 商店客服（上班時間週一～週五AM9:00-PM6:00 ）我們將竭誠為您服務，謝謝您的光臨，祝您購物愉快!!\n※例假日不出貨！",
						"openDate": 1278395809,
						"isSuperior": 0,
						"collectionCount": 60188,
						"storeDisplayInfo": {
							"showAnnouncement": 1,
							"showStoreFAQ": 1,
							"showProductQandA": 1,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "createtime",
							"searchBrowseMode": "image",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "createtime"
						},
						"storeEvaluation": {
							"shippingVelocity": "2.7",
							"replyVelocity": "0.3",
							"shortRate": "0.4"
						},
						"ratingScore": {
							"ratingAverage": 9.2,
							"quality": 8.9,
							"service": 9.2,
							"deliver": 9.3
						},
						"pageView": 186734
					}, {
						"storeId": "taiji19810829",
						"storeName": "TAIJI",
						"shortcutName": "潮流男裝TAIJI",
						"isOpen": 1,
						"shortDescription": "【TAIJI】引進美．日街頭風格商品，融合時尚、街頭、潮流等元素，賦予顧客豐富多樣化的搭配選擇。售後負責，讓所有顧客都能放心且愉快的與我們交易。",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/2aDGWt01aPMtp8fujL.XOw--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/taiji19810829-psBanner-8747xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/nZdMotLMzr0kb9cj15Qk8A--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/taiji19810829-psBanner-8747xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/r50Y1gZRTeOCDSJzwBETQg--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/taiji19810829-mthumb-0787xf3x0144x0144_m.jpg",
						"announcement": "超級商城２０１７年度男裝 焦點名店 TAIJI\n歡迎使用超商取貨，外島金門、馬祖、澎湖、綠島等買家一律用掛號寄送",
						"openDate": 1320633782,
						"isSuperior": 0,
						"collectionCount": 49057,
						"storeDisplayInfo": {
							"showAnnouncement": 1,
							"showStoreFAQ": 1,
							"showProductQandA": 1,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "sc_salerank",
							"searchBrowseMode": "image",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "sc_salerank"
						},
						"storeEvaluation": {
							"shippingVelocity": "5.4",
							"replyVelocity": "0.7",
							"shortRate": "2.1"
						},
						"ratingScore": {
							"ratingAverage": 8,
							"quality": 8.2,
							"service": 8.2,
							"deliver": 7.8
						},
						"pageView": 13517
					}, {
						"storeId": "redtree",
						"storeName": "獨具衣格中大尺碼",
						"shortcutName": "獨具衣格中大碼",
						"isOpen": 1,
						"shortDescription": "不定期上新款  ✔日韓進口商品熱銷中 ✔溫暖冬日單品上架\n全館現貨，不用等 ♥",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/Xs2LalZI6fEZjG_sQxb3uA--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/redtree-psBanner-9398xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/5zcEIZUSfxkPuhBGNXOwzw--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/redtree-psBanner-9398xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/OVQ7xVKqdMaCGMTo30V0yw--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/redtree-mthumb-7050xf3x0144x0144_m.jpg",
						"announcement": "本館現貨供應！\r\n消費滿$800元免運，配合YAHOO超級商城不定時推出各種活動！\r\n\r\n現貨出清$99、$168、$199等商品大受好評！\r\n數量有限，售完為止！請美眉們盡快搶購！",
						"openDate": 1283939781,
						"isSuperior": 0,
						"collectionCount": 12358,
						"storeDisplayInfo": {
							"showAnnouncement": 1,
							"showStoreFAQ": 0,
							"showProductQandA": 1,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "createtime",
							"searchBrowseMode": "image",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "sc_salerank"
						},
						"storeEvaluation": {
							"shippingVelocity": "2.1",
							"replyVelocity": "0.7",
							"shortRate": "0.7"
						},
						"ratingScore": {
							"ratingAverage": 9.3,
							"quality": 9.2,
							"service": 9.3,
							"deliver": 9.4
						},
						"pageView": 48632
					}, {
						"storeId": "eekorea",
						"storeName": "日秀衣韓館",
						"shortcutName": "日秀衣韓館",
						"isOpen": 1,
						"shortDescription": "衣韓館秉持著最熱誠.負責的態度服務消費者,受到消費者的支持與肯定\n2009年3月份開始在超級商城提供更安心與更有保障的服務品質\n讓你安心選購",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/pz41ouSRHLiVUMeRzNUiuA--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/eekorea-psBanner-9583xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/IG5kRjXBtRrlnFUJIdiUJQ--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/eekorea-psBanner-9583xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/f/i/tw/mall/yps/m_shortcut_02.png",
						"announcement": "☆近期接獲不明人士假冒本公司客服/金融機構/檢調單位，與消費者聯繫，謊稱超級商城訂單有付款問題，進而要求至ATM提款機操作或提供付款資料，提醒您這是詐騙集團的手法，請不要輕易相信！\n\n☆購買前or優惠活動請先看《購物須知》和《常見FAQ》購買視同認同賣場作業規則\n☆下單務必填寫正確email以免日後無法聯繫視同放棄買家權益\n☆訂單成立就無法作修改金額及合併、加購訂單，也無法修改取件門市",
						"openDate": 1236182400,
						"isSuperior": 0,
						"collectionCount": 60879,
						"storeDisplayInfo": {
							"showAnnouncement": 1,
							"showStoreFAQ": 1,
							"showProductQandA": 0,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "sc_salerank",
							"searchBrowseMode": "image",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "sc_salerank"
						},
						"storeEvaluation": {
							"shippingVelocity": "10.3",
							"replyVelocity": "0.9",
							"shortRate": "1.0"
						},
						"ratingScore": {
							"ratingAverage": 7.4,
							"quality": 7.7,
							"service": 7.7,
							"deliver": 7.1
						},
						"pageView": 74444
					}, {
						"storeId": "s3",
						"storeName": "小三美日",
						"shortcutName": "小三美日商城店",
						"isOpen": 1,
						"shortDescription": "小三美日批發價販售各國最新保養品彩妝，保證正品。與世界同步掌握最新訊息，誠信可靠，快速寄送，貼心服務就是我們的宗旨。\n\n熱烈販售中~歡迎光臨",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/upL9j2gcxd9sKb02wDT9jA--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/s3-psBanner-7732xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/YPKgTO_99QS23TSFx5fQgQ--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/s3-psBanner-7732xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/lUDgw_Ql5rIxHTBRoYUNgA--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/s3-mthumb-8644xf3x0144x0144_m.jpg",
						"announcement": "★當日上午8點前訂單才會於當日出貨(假日外)，急單買家請注意!\n★購物前請詳讀【購物須知】、【商店客服→常見問題FAQ】，避免購物糾紛，有問題可寫信，緊急狀況請來電04-7771168 (週一至五)勿在備註欄留言！！\n★收件人請填寫真實姓名，避免收不到貨或無法領取招領郵件的狀況\n★免運門檻依公告所示，另選擇分期的買家請多注意＂分期有利息＂！",
						"openDate": 1366689464,
						"isSuperior": 1,
						"collectionCount": 395173,
						"storeDisplayInfo": {
							"showAnnouncement": 1,
							"showStoreFAQ": 1,
							"showProductQandA": 1,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "sc_salerank",
							"searchBrowseMode": "image",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "sc_salerank"
						},
						"storeEvaluation": {
							"shippingVelocity": "0.9",
							"replyVelocity": "0.4",
							"shortRate": "0.3"
						},
						"ratingScore": {
							"ratingAverage": 9.4,
							"quality": 9.2,
							"service": 9.4,
							"deliver": 9.5
						},
						"pageView": 740189
					}, {
						"storeId": "hongyuang",
						"storeName": "宏遠國際物聯",
						"shortcutName": "宏遠國際物聯",
						"isOpen": 1,
						"shortDescription": "進口各類生活百貨品，從最夯流行商品到日常生活用品、禮品一應俱全！ \n有商品急件諮詢請撥打02-22977900",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/Q551NO.yI0UGgIRuD.6NXQ--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/hongyuang-psBanner-7326xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/blTAn7iWuuPiKnghfdt9MQ--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/hongyuang-psBanner-7326xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/f/i/tw/mall/yps/m_shortcut_00.png",
						"announcement": "★若有商品急件諮詢以請撥打02-22977900客服專線 \n服務時間：9:00~12:00 13:00~18:00【例假日公休】\n本商店大部分都是現貨  \n選擇宅配更快速到貨唷 1~2天內能到貨\n選擇超商取貨付款約2~4天能到貨\n因單價較低關係 考量運費成本 本商店所有物品 只退不換 \n商品有瑕疵等問題請在收到貨後七日內點選交易紀錄 我要退貨 即可",
						"openDate": 1399552343,
						"isSuperior": 0,
						"collectionCount": 23119,
						"storeDisplayInfo": {
							"showAnnouncement": 1,
							"showStoreFAQ": 0,
							"showProductQandA": 0,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "sc_salerank",
							"searchBrowseMode": "both",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "sc_salerank"
						},
						"storeEvaluation": {
							"shippingVelocity": "3.5",
							"replyVelocity": "0.7",
							"shortRate": "0.1"
						},
						"ratingScore": {
							"ratingAverage": 8.4,
							"quality": 8.3,
							"service": 8.4,
							"deliver": 8.5
						},
						"pageView": 67487
					}, {
						"storeId": "miss38",
						"storeName": "miss38中大尺碼精品女裝",
						"shortcutName": "miss38中大尺碼女裝",
						"isOpen": 1,
						"shortDescription": "105KG肉感模特兒米亞，穿搭實拍，真正的大尺碼女裝(與一般尺碼比較，都偏大哦)\n七天鑑賞期免費退貨。\n台灣設計，自產自銷，專櫃品質，穿起來舒適&合身&顯瘦。",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/AYPANWetq0c9t5au4V.1LA--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/miss38-psBanner-6175xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/M5aEGhxbhijtBQ0TcWHJgg--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/miss38-psBanner-6175xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/G4pUJbQEdm4SdBefWhEvPA--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/miss38-mthumb-9227xf3x0144x0144_m.jpg",
						"announcement": "❤全館現貨提供~每日中午前訂單，當天出貨(例假日不寄送)\n❤宅配今天寄明天到(例假日不寄送)\n❤退款&帳款問題，請撥打：02-7722-9966超級商城客服中心查詢。(店家不經手帳款哦)\n❤超商取貨付款，是店家對於消費者的信任，但由於最近未取的人數增加，我們不得不提醒各位：\n【超商取貨付款達三次以上未取貨者，一律加入黑名單】\n【民法第367條：買受人對於出賣人，有交付約定價金及受領標的物之義物】",
						"openDate": 1374047456,
						"isSuperior": 0,
						"collectionCount": 11714,
						"storeDisplayInfo": {
							"showAnnouncement": 1,
							"showStoreFAQ": 0,
							"showProductQandA": 0,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "sc_salerank",
							"searchBrowseMode": "image",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "sc_salerank"
						},
						"storeEvaluation": {
							"shippingVelocity": "0.7",
							"replyVelocity": "0.7",
							"shortRate": "0.0"
						},
						"ratingScore": {
							"ratingAverage": 9.8,
							"quality": 9.7,
							"service": 9.8,
							"deliver": 9.9
						},
						"pageView": 85671
					}, {
						"storeId": "justkid",
						"storeName": "KID奇摩購物商城",
						"shortcutName": "KID奇摩購物商城",
						"isOpen": 1,
						"shortDescription": "希望大家看我的品牌一步一腳印的慢慢茁壯\n也希望這簡單卻有想法的LOGO\n可以帶給全世界更多的微笑，被更多的人看見",
						"largeImageUrl": "https://s.yimg.com/ut/api/res/1.2/z_7RTpm_vWr8Ua2E2.Ql9A--/YXBwaWQ9eXR3bWFsbDtoPTYwO3E9ODE7dz0zMDA-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/justkid-psBanner-7547xf3x0300x0060-m.jpg",
						"smallImageUrl": "https://s.yimg.com/ut/api/res/1.2/hxazSF92AOMiZQ00i3Ki6Q--/YXBwaWQ9eXR3bWFsbDtoPTM3O3E9Nzg7dz0xODU-/http://imgcld.zenfs.com:80/ps_image_prod/psBanner/justkid-psBanner-7547xf3x0300x0060-m.jpg",
						"iconUrl": "https://s.yimg.com/ut/api/res/1.2/r_H99gASLN.R0_J44Pvsfg--/YXBwaWQ9eXR3bWFsbDtoPTE0NDtxPTkwO3c9MTQ0/http://imgcld.zenfs.com:80/ps_image_prod/mthumb/justkid-mthumb-3487xf3x0144x0144_m.jpg",
						"announcement": null,
						"openDate": 1476944583,
						"isSuperior": 0,
						"collectionCount": 7371,
						"storeDisplayInfo": {
							"showAnnouncement": 1,
							"showStoreFAQ": 1,
							"showProductQandA": 0,
							"homeBrowseMode": "image",
							"homeBrowseSortOrder": "desc",
							"homeBrowseSortBy": "rank",
							"searchBrowseMode": "both",
							"searchBrowseSortOrder": "desc",
							"searchBrowseSortBy": "rank"
						},
						"storeEvaluation": {
							"shippingVelocity": "1.5",
							"replyVelocity": "0",
							"shortRate": "0.0"
						},
						"ratingScore": {
							"ratingAverage": 9.6,
							"quality": 9.7,
							"service": 9.7,
							"deliver": 9.5
						},
						"pageView": 4296
					}],
					"items": [{
						"contentId": "taiji19810829",
						"contentType": "TRENDING_PRODUCTS",
						"contentSubType": null,
						"l1Categories": [152982533, 152981801],
						"l2Categories": [152982534, 152981802, 979408410, 152982021],
						"l3Categories": [152981803, 152982051, 152982109, 152982547, 152982041],
						"tags": [],
						"storeId": "taiji19810829",
						"time": "2017-07-17T08:26:12Z",
						"content": {
							"products": [{
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Nrsw4xRKNsIFJwMh2Wegag--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0598134184170-item-8080xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0598134184170",
								"price": 480,
								"productId": "p0598134184170",
								"productName": "休閒涼鞋‧情侶款厚底帆布防滑平底沙灘涼鞋‧一色【NKST7501】-TAIJI-",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 12
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/NZqeJ5u8ebSS3ruh76yjvg--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p059849052080-item-6332xf3x0400x0400-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p059849052080",
								"price": 199,
								"productId": "p059849052080",
								"productName": "百搭皮帶【NX3004】街頭風格‧純色百搭款雙環釦帆布皮帶‧十色‧皮革/字母/編織/雷朋",
								"rating": 4,
								"ratingCount": 12,
								"saleRank": 10
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/x30kSHhH7A6mLb0muYufiQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0598130251624-item-4792xf3x0400x0400-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0598130251624",
								"price": 580,
								"productId": "p0598130251624",
								"productName": "風衣外套‧暗黑系斗篷連帽長版風衣外套‧一色‧加大尺碼【NTJD045】-TAIJI-",
								"rating": 5,
								"ratingCount": 1,
								"saleRank": 7
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xvmoGfOD7I4wkeW5GYUdAg--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p059877800712-item-1568xf3x0400x0400-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p059877800712",
								"price": 580,
								"productId": "p059877800712",
								"productName": "大尺碼短褲 街頭風格‧側邊立體口袋設計造型車線休閒工作短褲‧大尺碼‧四色【NTJB1324】-TAIJI-",
								"rating": 4,
								"ratingCount": 2,
								"saleRank": 6
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/.BIxu0FY1DmqhRXHRNjRgQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p059849045886-item-7980xf3x0400x0400-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p059849045886",
								"price": 580,
								"productId": "p059849045886",
								"productName": "大尺碼短褲 街頭風格‧側邊立體口袋設計造型車線休閒工作短褲‧大尺碼‧四色【NTJB1324】-TAIJI-",
								"rating": 5,
								"ratingCount": 1,
								"saleRank": 6
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/S5X2AZYtZmy9k8N1CkWmIA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0598134196030-item-0655xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0598134196030",
								"price": 350,
								"productId": "p0598134196030",
								"productName": "情侶潮流短T‧情侶款色塊小丑印花寬版圓領棉質短T‧一色【NJ0427】-TAIJI-",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 6
							}]
						}
					}, {
						"contentId": "spao",
						"contentType": "TRENDING_PRODUCTS",
						"contentSubType": null,
						"l1Categories": [152981801],
						"l2Categories": [152982021, 152981802],
						"l3Categories": [152981803, 152982036, 152981857, 152982023, 152982041],
						"tags": [],
						"storeId": "spao",
						"time": "2017-07-17T08:25:47Z",
						"content": {
							"products": [{
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/e60SWU33Yf8ISg06aPxPdg--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0385130007138-item-0844xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0385130007138",
								"price": 390,
								"productId": "p0385130007138",
								"productName": "SPAO男款抽繩伸縮休閒短褲-共5色",
								"rating": 4,
								"ratingCount": 10,
								"saleRank": 18
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/CLcXTOcDOD2fq_VQtDvLhg--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0385130034996-item-7394xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0385130034996",
								"price": 390,
								"productId": "p0385130034996",
								"productName": "SPAO女款迪士尼聯名款黛西LOGO白色T恤",
								"rating": 5,
								"ratingCount": 3,
								"saleRank": 13
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/nhmXJtInh4h5J1i77oe3IA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0385130007158-item-1893xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0385130007158",
								"price": 1090,
								"productId": "p0385130007158",
								"productName": "SPAO男款刷破反摺牛仔短褲",
								"rating": 5,
								"ratingCount": 3,
								"saleRank": 10
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/amOdR7skltWu3DghSZKqpw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0385130008953-item-5714xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0385130008953",
								"price": 390,
								"productId": "p0385130008953",
								"productName": "SPAO男款迪士尼唐老鴨人物短袖T恤",
								"rating": 4,
								"ratingCount": 7,
								"saleRank": 8
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/0k8C8i.0lO6ikj_4NBYjmg--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0385132125708-item-3889xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0385132125708",
								"price": 590,
								"productId": "p0385132125708",
								"productName": "SPAO女款英文碎花背心傘洋-共2色",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 8
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/jQ.qlKObHX2s8q8hKYY3lg--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0385130034991-item-7475xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0385130034991",
								"price": 390,
								"productId": "p0385130034991",
								"productName": "SPAO女款迪士尼聯名款小鹿斑比反摺袖LOGO印花T恤",
								"rating": 4,
								"ratingCount": 10,
								"saleRank": 8
							}]
						}
					}, {
						"contentId": "redtree",
						"contentType": "TRENDING_PRODUCTS",
						"contentSubType": null,
						"l1Categories": [152982533, 152981801],
						"l2Categories": [152981957, 152982567],
						"l3Categories": [152989348, 2144910117, 2144910139, 2144910123],
						"tags": [],
						"storeId": "redtree",
						"time": "2017-07-17T08:24:56Z",
						"content": {
							"products": [{
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/7bj.jhdGSbQZ6Rzygdfd5w--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0593130491097-item-4022xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0593130491097",
								"price": 480,
								"productId": "p0593130491097",
								"productName": "棉麻 文藝風幾何洋裝-中大尺碼 獨具衣格",
								"rating": 5,
								"ratingCount": 1,
								"saleRank": 10
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/RRUaCeWglzQXWklbO8G4Bg--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0593132079580-item-1370xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0593132079580",
								"price": 399,
								"productId": "p0593132079580",
								"productName": "棉麻 上寬下窄顯瘦九分褲 獨具衣格",
								"rating": 5,
								"ratingCount": 1,
								"saleRank": 9
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/yPIjixxk13y2LBjkMv2HWg--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0593123439669-item-2381xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0593123439669",
								"price": 199,
								"productId": "p0593123439669",
								"productName": "輕量尼龍 防潑水 三層手拿包 錢包 出國超好用(大號) 獨具衣格",
								"rating": 5,
								"ratingCount": 2,
								"saleRank": 9
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/otWvly7GEDxKMz.mH2m_IQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0593128257230-item-1373xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0593128257230",
								"price": 380,
								"productId": "p0593128257230",
								"productName": "曼谷直送 襯衫領拼布洋裝-大尺碼 獨具衣格",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 9
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/otorn0O6nwY5C20MbQtc9g--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0593135183806-item-9747xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0593135183806",
								"price": 499,
								"productId": "p0593135183806",
								"productName": "棉麻 袖口刺繡前短後長長版上衣-大尺碼 獨具衣格",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 8
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/osWq5kqT7jU3TfxS9gqrsg--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0593132934656-item-6948xf3x0584x0579-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0593132934656",
								"price": 580,
								"productId": "p0593132934656",
								"productName": "棉麻 素面顯瘦縮腰洋裝-大尺碼 獨具衣格",
								"rating": 5,
								"ratingCount": 1,
								"saleRank": 8
							}]
						}
					}, {
						"contentId": "s3",
						"contentType": "NEW_PRODUCTS",
						"contentSubType": null,
						"l1Categories": [152983759, 152982144],
						"l2Categories": [2144420546, 152982145, 2144893526],
						"l3Categories": [152983798, 152989261, 152982383],
						"tags": [],
						"storeId": "s3",
						"time": "2017-07-17T08:22:00Z",
						"content": {
							"products": [{
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/.sd8_50XjDavPLO9QE8Vhw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0486137386881-item-8380xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0486137386881",
								"price": 29,
								"productId": "p0486137386881",
								"productName": "韓國 哆啦A夢／皮卡丘 吉拿棒餅乾(20g) 兩款可選【小三美日】團購/進口零食/POKEMON寶可夢",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/3mTYfr7Exh0MyHrO8NW2Uw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0486137385838-item-2145xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0486137385838",
								"price": 79,
								"productId": "p0486137385838",
								"productName": "韓國 小小兵造型軟糖(52g) 香蕉／柑橘 兩款可選【小三美日】團購/進口零食",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/K_L69Nma_X2.9RAxAFMKLQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0486137378165-item-4891xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0486137378165",
								"price": 88,
								"productId": "p0486137378165",
								"productName": "韓國 小小兵蜂蜜／辣雞花生巧克力棒(盒裝)3入 兩款可選【小三美日】團購/進口零食",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/iuiG3ozdOFsG0Hrsmr4X.A--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0486137377625-item-0368xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0486137377625",
								"price": 330,
								"productId": "p0486137377625",
								"productName": "韓國 小小兵蜂蜜花生巧克力棒(存錢筒罐裝)8入【小三美日】團購/進口零食",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Q4Izz1rwRRcpxmqYUrHU.w--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0486137377023-item-3094xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0486137377023",
								"price": 199,
								"productId": "p0486137377023",
								"productName": "Swissvita 薇佳 微晶3D全能美白精華(5g)【小三美日】",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/kRnoJIpirAeozZA9l5NRhw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0486137376104-item-6068xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0486137376104",
								"price": 499,
								"productId": "p0486137376104",
								"productName": "GALENIC 婕若琳(ELANCYL伊蘭纖姿) 緊緻撫紋精華(75ml)【小三美日】",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}]
						}
					}, {
						"contentId": "justkid",
						"contentType": "TRENDING_PRODUCTS",
						"contentSubType": null,
						"l1Categories": [152981801, 152983922],
						"l2Categories": [152981802, 152982021, 979277179],
						"l3Categories": [152981803, 152982023, 979289903],
						"tags": [],
						"storeId": "justkid",
						"time": "2017-07-17T08:21:10Z",
						"content": {
							"products": [{
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/DPNsd6aRSqg92uaElKEkiw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0698136489998-item-4726xf3x0750x0750-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0698136489998",
								"price": 1380,
								"productId": "p0698136489998",
								"productName": "KID ® Outdoor-PONCHO Rooster 浴巾衣 雞年限定 岩灰",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 3
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/PL16sc4yIiHnLR2xEjLhjA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0698136489806-item-0899xf3x0750x0750-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0698136489806",
								"price": 1380,
								"productId": "p0698136489806",
								"productName": "KID ® Outdoor-PONCHO Rooster 浴巾衣 雞年限定 珊瑚紅",
								"rating": 5,
								"ratingCount": 1,
								"saleRank": 3
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/0QD7ndsvLiuTUUcs7crRyQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0698117755635-item-8270xf3x0684x0684-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0698117755635",
								"price": 880,
								"productId": "p0698117755635",
								"productName": "KID ® Doze Off T-shirt 打瞌睡短Tee 女版 黑/白/灰/深藍 四色",
								"rating": 5,
								"ratingCount": 1,
								"saleRank": 2
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/_1aP.kU0.Za9zMp1GoMOxQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0698117495483-item-1479xf3x0684x0684-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0698117495483",
								"price": 980,
								"productId": "p0698117495483",
								"productName": "KID ® T-shirt Olive Green Camo 迷彩短Tee 黑/白 兩色",
								"rating": 4,
								"ratingCount": 38,
								"saleRank": 2
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/YdwqtctXD385Cy4qn7xJwg--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0698117495013-item-6275xf3x0684x0684-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0698117495013",
								"price": 980,
								"productId": "p0698117495013",
								"productName": "KID ® T-shirt Pirate 海盜短Tee 黑/白 兩色",
								"rating": 5,
								"ratingCount": 2,
								"saleRank": 1
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/dT2uCmL7aUtURYSUKrH4EA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0698136496638-item-8599xf3x0750x0750-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0698136496638",
								"price": 999,
								"productId": "p0698136496638",
								"productName": "KID ® 電影《報告老師！怪怪怪怪物！》聯名T+口罩 套組",
								"rating": 5,
								"ratingCount": 1,
								"saleRank": 1
							}]
						}
					}, {
						"contentId": "edome",
						"contentType": "TRENDING_PRODUCTS",
						"contentSubType": null,
						"l1Categories": [152983413],
						"l2Categories": [152983414, 979319352, 979269763],
						"l3Categories": [152983509, 152983461, 2144909072],
						"tags": [],
						"storeId": "edome",
						"time": "2017-07-17T08:18:35Z",
						"content": {
							"products": [{
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/_yEiYtuOD_cF6J7IyHY7VQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p010390229433-item-3104xf3x0750x0750-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p010390229433",
								"price": 670,
								"productId": "p010390229433",
								"productName": "SanDisk Ultra SD SDXC 64GB C10 48MB/S 320X 高速記憶卡 (免運 增你強/群光代理終身保固) 64G SDSDUNB-064G-GN3IN",
								"rating": 5,
								"ratingCount": 4,
								"saleRank": 9
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/zUDDsElx_BwDtrMBfkRvwA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0103123924924-item-8797xf3x0750x0750-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0103123924924",
								"price": 1190,
								"productId": "p0103123924924",
								"productName": "TOSHIBA 東芝 SD SDXC 64GB U3 C10 95MB/S 633X EXCERIA PRO 高速記憶卡 (免運 富基電通公司貨) 64G THN-N401S0640A4",
								"rating": 5,
								"ratingCount": 11,
								"saleRank": 8
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xDQsfl1UygRilABHYjEssQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0103118657957-item-5904xf3x0750x0750-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0103118658192",
								"price": 1220,
								"productId": "p0103118658192",
								"productName": "SanDisk Extreme PRO micro SD SDXC 64GB 95MB/S 633X V30 記憶卡 附轉卡 (免運 增你強/群光終身保固) 64G SDSQXXG-064G",
								"rating": 5,
								"ratingCount": 3,
								"saleRank": 6
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Zt1Nw_xyaaCXR4s9AmnQcA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p010390740027-item-0220xf3x0750x0750-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p010390740027",
								"price": 8600,
								"productId": "p010390740027",
								"productName": "RODE Video Mic Pro R 贈防風毛套 超指向性立體聲麥克風 (24期0利率 免運) 含Rycote Onboard避震座設計",
								"rating": 5,
								"ratingCount": 5,
								"saleRank": 6
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/RxYywSarv2vkFbxZ_kxGlg--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0103135562590-item-2727xf3x0750x0750-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0103135562590",
								"price": 36300,
								"productId": "p0103135562590",
								"productName": "SIGMA 24-70mm F2.8 DG OS HSM ART 防手震鏡頭 (24期0利率 免運 恆伸公司貨三年保固) 旅遊鏡",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 5
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/JmPIHGVUJ2SXIxSoIbfCeQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p010390234081-item-7491xf3x0750x0750-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p010390234081",
								"price": 1399,
								"productId": "p010390234081",
								"productName": "SanDisk Ultra micro SD SDXC 128GB 80MB/S 533X 高速記憶卡 附轉接卡 (免運 增你強/群光終身保固) 128G SDSQUNC-128G",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 5
							}]
						}
					}, {
						"contentId": "blueway",
						"contentType": "TRENDING_PRODUCTS",
						"contentSubType": null,
						"l1Categories": [152981801],
						"l2Categories": [152982021, 152981802],
						"l3Categories": [152982036, 152982035, 152981889, 152982028],
						"tags": [],
						"storeId": "blueway",
						"time": "2017-07-17T08:16:28Z",
						"content": {
							"products": [{
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/U4ZlfOVYE5pRwPyeCzz_Og--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0969134411801-item-5181xf3x1000x1000-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0969134411801",
								"price": 1280,
								"productId": "p0969134411801",
								"productName": "潑墨印花V領短TEE(米白) -地藏小王 BLUE WAY",
								"rating": 5,
								"ratingCount": 2,
								"saleRank": 7
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/TcTor_8ApgEP9NL8RKj7ng--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p096949985447-item-5735xf3x0500x0500-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p096949985447",
								"price": 1280,
								"productId": "p096949985447",
								"productName": "拉繩單口袋JEGGING 2色-BLUEWAY ET BOîTE 箱子",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 6
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/6TwMe3V_kXxtzQyKtrZ.dg--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0969109060263-item-0876xf3x1000x1000-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0969109060263",
								"price": 1280,
								"productId": "p0969109060263",
								"productName": "側臉畫龍POLO衫-地藏小王 BLUE WAY",
								"rating": 4,
								"ratingCount": 2,
								"saleRank": 5
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/3EtMyKn..Rt88kYj6Wt0eg--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0969109892369-item-3976xf3x1000x1000-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0969109892369",
								"price": 1980,
								"productId": "p0969109892369",
								"productName": "女貼布繡短褲 -地藏小王 BLUE WAY",
								"rating": 4,
								"ratingCount": 3,
								"saleRank": 5
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/sqAdi1_RmmoLrADbRHheFA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0969135072769-item-4899xf3x1000x1000-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0969135072769",
								"price": 1980,
								"productId": "p0969135072769",
								"productName": "地藏點陣圖騰精繡短褲(牛仔藍) -地藏小王 BLUE WAY",
								"rating": 3,
								"ratingCount": 1,
								"saleRank": 4
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/3qVeXQNk3wNE9ME7sCHLRw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0969134600935-item-7466xf3x1000x1000-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0969134600935",
								"price": 3280,
								"productId": "p0969134600935",
								"productName": "連身牛仔吊帶長褲 - BLUEWAY ET BOiTE 箱子",
								"rating": 5,
								"ratingCount": 1,
								"saleRank": 4
							}]
						}
					}, {
						"contentId": "allyoung",
						"contentType": "TRENDING_PRODUCTS",
						"contentSubType": null,
						"l1Categories": [152982144],
						"l2Categories": [152982145],
						"l3Categories": [18816104],
						"tags": [],
						"storeId": "allyoung",
						"time": "2017-07-17T08:15:39Z",
						"content": {
							"products": [{
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/gfiqoclzEOpw67RDWeODdQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p036038708886-item-8055xf3x0500x0500-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p036038708886",
								"price": 599,
								"productId": "p036038708886",
								"productName": "二人雙殺 Swissvita 薇佳 微晶3D全能洗顏霜 有效對抗空汙 100gX2入$599",
								"rating": 4,
								"ratingCount": 49,
								"saleRank": 59
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/i5HBbP.ko4Gw43cmt9kZCg--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p036044723513-item-2410xf3x0500x0500-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p036044723513",
								"price": 680,
								"productId": "p036044723513",
								"productName": "【限時第2件5折】Swissvita薇佳全能淡斑精華15g",
								"rating": 4,
								"ratingCount": 16,
								"saleRank": 37
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/KmdUbI.PpTLvIuT61KQMpg--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p036020515152-item-9544xf3x0500x0500-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p036020515152",
								"price": 699,
								"productId": "p036020515152",
								"productName": "【限時第2件5折】Swissvita薇佳 微晶3D全能美白精華30g",
								"rating": 4,
								"ratingCount": 11,
								"saleRank": 25
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/W9sn1BVBG3FP2IYYbratFA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p03604347618-item-9490xf3x0500x0500-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p03604347618",
								"price": 780,
								"productId": "p03604347618",
								"productName": "Swissvita薇佳微晶3D全能精華50g",
								"rating": 4,
								"ratingCount": 8,
								"saleRank": 19
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/rpR4HTyl.cqtqZ0eQkAaxw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0360110566845-item-8622xf3x0500x0500-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0360110566845",
								"price": 399,
								"productId": "p0360110566845",
								"productName": "Swissvita 薇佳 微晶3D全能洗顏霜 全新升級抗微粒汙染AC-11 X B12 100g",
								"rating": 4,
								"ratingCount": 9,
								"saleRank": 16
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/TrI7AtKhjQe9KHPlNoQU.w--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p03607166063-item-0161xf3x0500x0500-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p03607166063",
								"price": 580,
								"productId": "p03607166063",
								"productName": "Swissvita薇佳微晶3D全能眼霜15g",
								"rating": 4,
								"ratingCount": 14,
								"saleRank": 15
							}]
						}
					}, {
						"contentId": "50cutoff",
						"contentType": "TRENDING_PRODUCTS",
						"contentSubType": null,
						"l1Categories": [152982533, 152981801, 152982144, 152984184],
						"l2Categories": [152981802, 152982145, 2144442407, 152984346],
						"l3Categories": [794007435, 152981803, 2144442947, 152982247],
						"tags": [],
						"storeId": "50cutoff",
						"time": "2017-07-17T08:15:12Z",
						"content": {
							"products": [{
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/sFqk0X3nq4M.lx8ekiE0dw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0917100407372-item-9903xf3x0650x0652-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0917100407372",
								"price": 148,
								"productId": "p0917100407372",
								"productName": "50%OFF【J011455Gls】跑男楊穎baby同款太陽鏡5090潮復古T字韓版墨鏡男女太陽眼鏡附眼鏡盒",
								"rating": 5,
								"ratingCount": 1,
								"saleRank": 5
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/JUSWw6eslii8hyX9AYur3Q--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0917131454327-item-0338xf3x0650x0650-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0917131454327",
								"price": 348,
								"productId": "p0917131454327",
								"productName": "50%OFF SHOP一字領荷葉邊吊帶雪紡衫女裝寬鬆刺繡燈籠袖上衣（S-L）【G024554C】",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 3
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/MdaFxoEHg8RmRm.wLBAHXw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p091782569366-item-4750xf3x0650x0657-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p091782569366",
								"price": 48,
								"productId": "p091782569366",
								"productName": "50%OFF【L06060NT】超薄美甲貼紙指甲全貼指甲貼 甲油貼紙粉嫩可愛少女D系列",
								"rating": 5,
								"ratingCount": 1,
								"saleRank": 3
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/6SX1eXYXM3ZgSTL0DtdBCw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p091782567574-item-6695xf3x0650x0657-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p091782567574",
								"price": 48,
								"productId": "p091782567574",
								"productName": "50%OFF【L06056NT】指甲油美甲貼紙貼花 全貼16貼 歐美Angelababy金銀黑金屬",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 3
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/PxbRqgZbj651wsD40Tnbtw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0917134715396-item-5071xf3x0650x0650-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0917134715396",
								"price": 298,
								"productId": "p0917134715396",
								"productName": "50%OFF SHOP復仇者超級英雄袖套美國隊長蜘蛛蝙蝠俠超人夏季男女騎行戶外護臂【BD027602DN】",
								"rating": 5,
								"ratingCount": 1,
								"saleRank": 2
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/1QSCM98Jaf56I6G0Pcb1Uw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p091786459780-item-6821xf3x0650x0653-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p091786459780",
								"price": 68,
								"productId": "p091786459780",
								"productName": "50%OFF【L07359NT】花仙子系列指甲全貼14貼 QJ指甲貼",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 2
							}]
						}
					}, {
						"contentId": "2194360",
						"contentType": "PROMOTION",
						"contentSubType": "AmountUnitConstrain",
						"l1Categories": [152981801],
						"l2Categories": [152981957, 152981802],
						"l3Categories": [2144910129, 2144910139, 2144910117, 2144910134, 2144910123, 152981958, 152981968, 152981803, 152981879, 152981857, 152981978, 152981889, 152981974, 152981981],
						"tags": ["折扣活動", "75折"],
						"storeId": "ringbear",
						"time": "2017-07-17T08:00:00Z",
						"content": {
							"promotion": {
								"aggregateType": "NotAccumulated",
								"audienceType": "BasicPromo",
								"createdTime": "2017-07-17T07:10:26Z",
								"description": "※已享折扣商品，如與本活動抵觸，系統會自動選擇一種折扣計算喔～請水水們留意！",
								"endTime": "2017-07-24T02:59:59Z",
								"groupType": "PartialProduct",
								"isWithPreviousConstrain": 0,
								"link": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2194360&sid=ringbear",
								"presentType": "Percentage",
								"productLinkType": "Apply",
								"promotionDetailString": "滿件折扣活動，購物滿2件打75折。",
								"promotionId": "2194360",
								"promotionShortString": "滿2件75折",
								"promotionType": "AmountUnitConstrain",
								"promotionValue": 25,
								"startTime": "2017-07-17T08:00:00Z",
								"storeId": "ringbear",
								"title": "品牌日．2件75折",
								"updatedTime": "2017-07-17T08:00:08Z"
							},
							"products": [{
								"productId": "p0130107423175",
								"productName": "上衣--休閒街頭英文印圖前短後長棒球五分短袖上衣(黑.藍XL-5L)-D392眼圈熊中大尺碼",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Y2A.rdkxC08Y64IARot9.w--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0130107423175-item-4158xf3x0600x0600-m.jpg",
								"price": "450.0",
								"saleRank": "0",
								"link": "https://tw.mall.yahoo.com/item/p0130107423175"
							}, {
								"productId": "p0130101934498",
								"productName": "牛仔--甜美亮麗星星電視刺繡後開釦娃娃領丹寧上衣(深藍.淺藍XL-5L)-H169眼圈熊中大尺碼",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/6FfhHnBMim6ZDINg9J9k4w--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0130101934498-item-3918xf3x0600x0600-m.jpg",
								"price": "490.0",
								"saleRank": "1",
								"link": "https://tw.mall.yahoo.com/item/p0130101934498"
							}, {
								"productId": "p0130113656432",
								"productName": "棉衫--極致性感甜美風情圓領交叉美背格紋綁帶袖棉衫(黑.藍XL-5L)-U399眼圈熊中大尺碼★",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/mYmOc3IU8WWUtpLmS3gaIw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0130113656432-item-5043xf3x0600x0600-m.jpg",
								"price": "450.0",
								"saleRank": "0",
								"link": "https://tw.mall.yahoo.com/item/p0130113656432"
							}]
						}
					}, {
						"contentId": "2194419",
						"contentType": "PROMOTION",
						"contentSubType": "AmountUnitConstrain",
						"l1Categories": [152982533, 152982775, 152981801, 152983922],
						"l2Categories": [979277178, 152981957, 152982567, 152982776, 152981802],
						"l3Categories": [2144910129, 2144910139, 2144910117, 2144910024, 2144910134, 152982590, 152982591, 152981803, 794007010, 152981844, 152981991, 152982789],
						"tags": ["折扣活動"],
						"storeId": "redtree",
						"time": "2017-07-17T08:00:00Z",
						"content": {
							"promotion": {
								"aggregateType": "NotAccumulated",
								"audienceType": "BasicPromo",
								"createdTime": "2017-07-17T07:42:58Z",
								"description": "本活動與其他活動不可共用。活動特價商品無法單獨退貨，下單前請務必留意。",
								"endTime": "2017-07-24T02:59:59Z",
								"groupType": "PartialProduct",
								"isWithPreviousConstrain": 0,
								"link": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2194419&sid=redtree",
								"presentType": "Percentage",
								"productLinkType": "Apply",
								"promotionDetailString": "滿件折扣活動，購物滿1件打77折。",
								"promotionId": "2194419",
								"promotionShortString": "滿1件77折",
								"promotionType": "AmountUnitConstrain",
								"promotionValue": 23,
								"startTime": "2017-07-17T08:00:00Z",
								"storeId": "redtree",
								"title": "好評加碼！專區任選77折！",
								"updatedTime": "2017-07-17T08:00:08Z"
							},
							"products": [{
								"productId": "p059352201537",
								"productName": "§獨具衣格§㊣韓4119-8蕾絲橫條紋袖口抓皺造型上衣(兒童款)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/0oq_0dP55k1HToGg9A7x3g--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p059352201537-item-7463xf3x0360x0360-m.jpg",
								"price": "840.0",
								"saleRank": "0",
								"link": "https://tw.mall.yahoo.com/item/p059352201537"
							}, {
								"productId": "p05933514316",
								"productName": "棉T 蝴蝶結裝飾GIRL燙鑽假兩件式棉質上衣-獨具衣格中大尺碼",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Vs5AlVpNaa1g1htJUf9sdw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p05933514316-item-6089xf3x0360x0360-m.jpg",
								"price": "390.0",
								"saleRank": "0",
								"link": "https://tw.mall.yahoo.com/item/p05933514316"
							}, {
								"productId": "p05933514382",
								"productName": "棉T 公主袖FOLLO燙鑽裝飾假兩件式棉質上衣-獨具衣格中大尺碼",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/CIIr1bglMN2fJoiS2vCCxQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p05933514382-item-0971xf3x0360x0360-m.jpg",
								"price": "390.0",
								"saleRank": "0",
								"link": "https://tw.mall.yahoo.com/item/p05933514382"
							}]
						}
					}, {
						"contentId": "2194404",
						"contentType": "PROMOTION",
						"contentSubType": "AmountUnitConstrain",
						"l1Categories": [152982533, 152981801],
						"l2Categories": [152981957, 152982567],
						"l3Categories": [2144910139, 2144910117, 2144910123, 152982587],
						"tags": ["折扣活動", "5折"],
						"storeId": "redtree",
						"time": "2017-07-17T08:00:00Z",
						"content": {
							"promotion": {
								"aggregateType": "NotAccumulated",
								"audienceType": "BasicPromo",
								"createdTime": "2017-07-17T07:32:22Z",
								"description": "本活動與其他活動不可共用，活動特價商品無法單獨退貨，下單前請務必留意。",
								"endTime": "2017-07-24T02:59:59Z",
								"groupType": "PartialProduct",
								"isWithPreviousConstrain": 0,
								"link": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2194404&sid=redtree",
								"presentType": "Percentage",
								"productLinkType": "Apply",
								"promotionDetailString": "滿件折扣活動，購物滿1件打5折。",
								"promotionId": "2194404",
								"promotionShortString": "滿1件5折",
								"promotionType": "AmountUnitConstrain",
								"promotionValue": 50,
								"startTime": "2017-07-17T08:00:00Z",
								"storeId": "redtree",
								"title": "好評加碼！專區任選5折！",
								"updatedTime": "2017-07-17T08:00:08Z"
							},
							"products": [{
								"productId": "p0593103849782",
								"productName": "泰國曼谷直送-音符鐵塔印花雙口袋中長版上衣-大尺碼-獨具衣格",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/h3aVeOUhgwMffM8N2jCWuw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0593103849782-item-5451xf3x0360x0360-m.jpg",
								"price": "680.0",
								"saleRank": "0",
								"link": "https://tw.mall.yahoo.com/item/p0593103849782"
							}, {
								"productId": "p0593101750481",
								"productName": "洋裝-卡通造型牛仔漸層洋裝(邑)-大尺碼-獨具衣格",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Ky07XGGTxwd6o0p6yAVVyw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0593101750481-item-5886xf3x0360x0360-m.jpg",
								"price": "880.0",
								"saleRank": "0",
								"link": "https://tw.mall.yahoo.com/item/p0593101750481"
							}, {
								"productId": "p0593105777396",
								"productName": "日本直送 千紙鶴印花棉麻洋裝(邑)-大尺碼-獨具衣格",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/lU6.lI_wrrpcZ_dizXfObA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0593105777396-item-4543xf3x0360x0360-m.jpg",
								"price": "880.0",
								"saleRank": "0",
								"link": "https://tw.mall.yahoo.com/item/p0593105777396"
							}]
						}
					}, {
						"contentId": "2193600",
						"contentType": "PROMOTION",
						"contentSubType": "AmountUnitConstrain",
						"l1Categories": [152981801],
						"l2Categories": [152982118],
						"l3Categories": [152989362, 152982122, 152982119],
						"tags": ["買多折多"],
						"storeId": "klu",
						"time": "2017-07-17T08:00:00Z",
						"content": {
							"promotion": {
								"aggregateType": "Accumulated",
								"audienceType": "BasicPromo",
								"createdTime": "2017-07-15T09:43:19Z",
								"description": "本活動僅適用商城平台 / 專區兩件折150元 / Kelly Love將保留變更商品及終止活動的權利。",
								"endTime": "2017-07-31T06:59:59Z",
								"groupType": "PartialProduct",
								"isWithPreviousConstrain": 0,
								"link": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2193600&sid=klu",
								"presentType": "Money",
								"productLinkType": "Apply",
								"promotionDetailString": "滿件折扣活動，購物滿2件現折150元、滿4件現折300元，依此類推。",
								"promotionId": "2193600",
								"promotionShortString": "滿2件折$150",
								"promotionType": "AmountUnitConstrain",
								"promotionValue": 150,
								"startTime": "2017-07-17T08:00:00Z",
								"storeId": "klu",
								"title": "我挺妳 - 二件830↗",
								"updatedTime": "2017-07-17T08:14:48Z"
							},
							"products": [{
								"productId": "p031541507171",
								"productName": "魅力好感機能調整胸罩．包覆副乳防止外擴．B/C/D/E 罩【S88-星夜藍】凱莉愛內衣",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/dDCIbzLiXQJaTg_LeLBAlw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p031541507171-item-4814xf3x0600x0600-m.jpg",
								"price": "590.0",
								"saleRank": "1",
								"link": "https://tw.mall.yahoo.com/item/p031541507171"
							}, {
								"productId": "p0315104747825",
								"productName": "玩美藝想蕾絲內衣. 吸濕排汗. 肩帶加寬2cm. 脥邊加寬. A/B/C罩 4色售【5857－甜橙膚】凱莉愛內衣",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/cCXxHD7A7pfCm2FpJcyykA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0315104747825-item-5297xf3x0600x0600-m.jpg",
								"price": "490.0",
								"saleRank": "4",
								"link": "https://tw.mall.yahoo.com/item/p0315104747825"
							}, {
								"productId": "p0315105226635",
								"productName": "玩美藝想蕾絲內衣. 吸濕排汗. 肩帶加寬2cm. 脥邊加寬. A/B/C罩 4色售【5857－銀杏灰】凱莉愛內衣",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/bsL0Q4b16Nss41p4XjpuaQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0315105226635-item-2922xf3x0600x0600-m.jpg",
								"price": "490.0",
								"saleRank": "5",
								"link": "https://tw.mall.yahoo.com/item/p0315105226635"
							}]
						}
					}, {
						"contentId": "2193599",
						"contentType": "PROMOTION",
						"contentSubType": "AmountUnitConstrain",
						"l1Categories": [152981801],
						"l2Categories": [152981957, 152982118],
						"l3Categories": [152982122, 152982119, 152981987],
						"tags": ["買多折多"],
						"storeId": "klu",
						"time": "2017-07-17T08:00:00Z",
						"content": {
							"promotion": {
								"aggregateType": "Accumulated",
								"audienceType": "BasicPromo",
								"createdTime": "2017-07-15T09:30:44Z",
								"description": "本活動僅適用商城平台 / 專區兩件折150元 / Kelly Love將保留變更商品及終止活動的權利。",
								"endTime": "2017-07-31T06:59:59Z",
								"groupType": "PartialProduct",
								"isWithPreviousConstrain": 0,
								"link": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2193599&sid=klu",
								"presentType": "Money",
								"productLinkType": "Apply",
								"promotionDetailString": "滿件折扣活動，購物滿2件現折150元、滿4件現折300元，依此類推。",
								"promotionId": "2193599",
								"promotionShortString": "滿2件折$150",
								"promotionType": "AmountUnitConstrain",
								"promotionValue": 150,
								"startTime": "2017-07-17T08:00:00Z",
								"storeId": "klu",
								"title": "我罩妳 - 兩件現折150！",
								"updatedTime": "2017-07-17T08:16:55Z"
							},
							"products": [{
								"productId": "p031554923566",
								"productName": "蕾絲繡花大罩杯胸罩．脥邊加高．台灣製． E/F/G罩【1242－質感灰】凱莉愛內衣",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/32a5.PQnodpqPJ5vPxGXBw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p031554923566-item-2108xf3x0600x0600-m.jpg",
								"price": "550.0",
								"saleRank": "0",
								"link": "https://tw.mall.yahoo.com/item/p031554923566"
							}, {
								"productId": "p031595646873",
								"productName": "蕾絲繡花全罩式胸罩. 脥邊加高. 高背片. H罩【S55－奶泡褐】凱莉愛內衣",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/eazDCVOS7NwLphH5yTbaQQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p031595646873-item-2006xf3x0600x0600-m.jpg",
								"price": "690.0",
								"saleRank": "3",
								"link": "https://tw.mall.yahoo.com/item/p031595646873"
							}, {
								"productId": "p031595644461",
								"productName": "蕾絲繡花全罩式胸罩. 脥邊加高. 高背片. D/E/F/G罩【S55－深海藍】凱莉愛內衣",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/.GnPCdsnNbFCxz120UWmOA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p031595644461-item-5159xf3x0600x0600-m.jpg",
								"price": "590.0",
								"saleRank": "6",
								"link": "https://tw.mall.yahoo.com/item/p031595644461"
							}]
						}
					}, {
						"contentId": "hongyuang",
						"contentType": "NEW_PRODUCTS",
						"contentSubType": null,
						"l1Categories": [152983413, 152983922, 152984184],
						"l2Categories": [979277178, 152983671, 152984346, 152984185, 794002330],
						"l3Categories": [152983733, 794007010, 152984211, 794007013, 152985645, 152984358],
						"tags": [],
						"storeId": "hongyuang",
						"time": "2017-07-17T07:22:26Z",
						"content": {
							"products": [{
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xx0VGvJLGZIF5YJOX.FJrw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0596137378114-item-9432xf3x0790x0527-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0596137378114",
								"price": 299,
								"productId": "p0596137378114",
								"productName": "（現貨+預購）爆款創意仿真大蟑螂小強抱枕毛绒玩具古怪玩偶",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/S6yb3gm3pcJ0dIug0BHyUQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0596137186166-item-4399xf3x0833x0591-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0596137186166",
								"price": 250,
								"productId": "p0596137186166",
								"productName": "強力電動抽氣泵 充氣泵 電動打氣機 電動抽氣機 充氣機 游泳圈 橡皮艇 充氣床",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/zC0XWaGp0y77WpNNaWty5g--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0596137067242-item-6040xf3x0800x0800-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0596137067242",
								"price": 250,
								"productId": "p0596137067242",
								"productName": "INTEX同款潮流休閒充氣浮排 水上浮床 漂浮床 水上休閒充氣躺椅",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 1
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ifCGC5UTMv7dJ5XRMgyN.A--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0596137043798-item-1855xf3x0832x0834-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0596137043798",
								"price": 98,
								"productId": "p0596137043798",
								"productName": "spin the shot 箭頭轉盤杯 酒杯遊戲 生日派對聚會遊戲",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 2
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/YB9uuL3VCobP6cIRgo_oAA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0596137041836-item-0558xf3x0832x0835-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0596137041836",
								"price": 20,
								"productId": "p0596137041836",
								"productName": "創意一次性封口製冰袋 DIY冰袋 冰塊模具 一包10入",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/YUbmKCJvKZHnkGgvc77BzA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0596136893986-item-3397xf3x0800x0800-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0596136893986",
								"price": 399,
								"productId": "p0596136893986",
								"productName": "極久酷冰杯 保冰24小時 保冷杯 水壺 冰塊不融化 夏天水壺 炒冰機 冰沙杯",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 27
							}]
						}
					}, {
						"contentId": "edome",
						"contentType": "NEW_PRODUCTS",
						"contentSubType": null,
						"l1Categories": [152983413],
						"l2Categories": [979319352],
						"l3Categories": [2144403430, 152983500],
						"tags": [],
						"storeId": "edome",
						"time": "2017-07-17T07:10:20Z",
						"content": {
							"products": [{
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xPlQIC8tEOqU4VvTsEieCw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0103137376557-item-2450xf3x0745x0745-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0103137376557",
								"price": 1200,
								"productId": "p0103137376557",
								"productName": "ARTISAN & ARTIST ACAM-108 紅色 經典款相機背帶 (24期0利率 免運 正成公司貨) 肩帶 A&A",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/glXCXLZf2h_661STwzgJGg--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0103137376435-item-1387xf3x0745x0745-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0103137376435",
								"price": 1200,
								"productId": "p0103137376435",
								"productName": "ARTISAN & ARTIST ACAM-108 紅色 經典款相機背帶 (24期0利率 免運 正成公司貨) 肩帶 A&A",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/n3BluRoDtSBHrt7uPzkVPw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0103137375631-item-2153xf3x0745x0745-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0103137375631",
								"price": 1200,
								"productId": "p0103137375631",
								"productName": "ARTISAN & ARTIST ACAM-108 卡其色 經典款相機背帶 (24期0利率 免運 正成公司貨) 肩帶 A&A",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/k13ONWCqfxUDJs3hNOY6xQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0103137375509-item-5880xf3x0745x0745-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0103137375509",
								"price": 1200,
								"productId": "p0103137375509",
								"productName": "ARTISAN & ARTIST ACAM-108 卡其色 經典款相機背帶 (24期0利率 免運 正成公司貨) 肩帶 A&A",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/u1FaxKccU6MPVtVWDkSSUA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0103137374319-item-5752xf3x0745x0745-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0103137374319",
								"price": 1200,
								"productId": "p0103137374319",
								"productName": "ARTISAN & ARTIST ACAM-108 黑色 經典款相機背帶 (24期0利率 免運 正成公司貨) 肩帶 A&A",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/lGF0ynPawSoDTbii3esciw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0103137372801-item-1366xf3x0745x0745-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0103137372801",
								"price": 1200,
								"productId": "p0103137372801",
								"productName": "ARTISAN & ARTIST ACAM-108 黑色 經典款相機背帶 (24期0利率 免運 正成公司貨) 肩帶 A&A",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}]
						}
					}, {
						"contentId": "hl.jordenyah",
						"contentType": "TRENDING_PRODUCTS",
						"contentSubType": null,
						"l1Categories": [152981801],
						"l2Categories": [152981957],
						"l3Categories": [152981968, 152981981, 152981958],
						"tags": [],
						"storeId": "hl.jordenyah",
						"time": "2017-07-17T05:20:15Z",
						"content": {
							"products": [{
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/pQ_snTLsQ.Q6fX9lbOqdNA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0083128225607-item-6292xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0083128225607",
								"price": 390,
								"productId": "p0083128225607",
								"productName": "．GAG GLE超大尺碼．【17070001】夏日百搭輕薄涼感遮陽外套 5色",
								"rating": 4,
								"ratingCount": 6,
								"saleRank": 16
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/tJGCgJUFdaH85FX70pbwiw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0083134602848-item-0276xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0083134602848",
								"price": 390,
								"productId": "p0083134602848",
								"productName": "．GAG GLE超大尺碼．【17070198】可愛好感細緻龍貓棉上衣 2色",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 16
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/qKgL2K9NXeMAAQAy.ISpuQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0083134082371-item-1572xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0083134082371",
								"price": 890,
								"productId": "p0083134082371",
								"productName": "．HL超大尺碼．【17030010】豹紋絲巾鑽飾假兩件式雪紡上衣 2色",
								"rating": 5,
								"ratingCount": 1,
								"saleRank": 14
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Ny57Irzf6fCb0OaiXbSUUw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0083129915827-item-6378xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0083129915827",
								"price": 390,
								"productId": "p0083129915827",
								"productName": "．HL超大尺碼．【17050011】台灣製MIT☆輕透舒適系涼感短褲 3色",
								"rating": 4,
								"ratingCount": 3,
								"saleRank": 13
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/4EEebFXn1cSGL.c0HoplWA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0083136370515-item-2727xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0083136370515",
								"price": 690,
								"productId": "p0083136370515",
								"productName": "．HL超大尺碼．【17040075】輕穿層次條紋拼擺假兩件式棉上衣 2色",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 10
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/1zQRrGMjyUGFNHyyXwmc9A--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0083127146630-item-5619xf3x0600x0600-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0083127146630",
								"price": 259,
								"productId": "p0083127146630",
								"productName": "．HL超大尺碼．【17050015】人氣好評居家風柔棉質雙口袋舒適短褲 8色",
								"rating": 5,
								"ratingCount": 1,
								"saleRank": 9
							}]
						}
					}, {
						"contentId": "50cutoff",
						"contentType": "NEW_PRODUCTS",
						"contentSubType": null,
						"l1Categories": [152981801],
						"l2Categories": [152981802],
						"l3Categories": [152981857],
						"tags": [],
						"storeId": "50cutoff",
						"time": "2017-07-17T04:17:48Z",
						"content": {
							"products": [{
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Qz9NjmzUoFcE_1OZv1GL1Q--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0917137360100-item-8529xf3x0650x0650-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0917137360100",
								"price": 388,
								"productId": "p0917137360100",
								"productName": "50%OFF SHOP夏新款韓版氣質無袖背心裙顯瘦中長款女裝連衣裙(3色)(S-L)【G027843C】",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/zECLDmEBiCtKPD6VRaJwcQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0917137360038-item-6072xf3x0650x0650-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0917137360038",
								"price": 418,
								"productId": "p0917137360038",
								"productName": "50%OFF SHOP前短後長不規則無袖背心連衣裙亞麻長裙(3色)【G027842C】",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/WfX99h56HpwrPkTIW6hEKA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0917137359985-item-4174xf3x0650x0675-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0917137359985",
								"price": 418,
								"productId": "p0917137359985",
								"productName": "50%OFF SHOP實拍款時尚韓版一字領個性短袖顯瘦條紋連衣裙(1色)【G027840C】",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/61kZsfOn5jEN2XuRpjUgqw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0917137359867-item-2963xf3x0650x0653-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0917137359867",
								"price": 398,
								"productId": "p0917137359867",
								"productName": "50%OFF SHOP新款格子吊帶腰帶連衣裙(2色)【G027839C】-洋裝襯衫長裙大衣大學t短T背心針織",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/dRgd4hmxCzBXhCyLCbYonQ--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0917137359805-item-3083xf3x0650x0650-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0917137359805",
								"price": 348,
								"productId": "p0917137359805",
								"productName": "50%OFF SHOP韓版寬鬆短袖字母t恤女中長款百搭學生顯瘦上衣潮(2色)【G027838C】",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}, {
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/BKzgV.MNiz.w_lodPCz6Pw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0917137359753-item-0067xf3x0650x0650-m.jpg",
								"link": "https://tw.mall.yahoo.com/item/p0917137359753",
								"price": 388,
								"productId": "p0917137359753",
								"productName": "50%OFF SHOP夏新款女裝韓版時尚氣質休閒露肩寬鬆A字連衣裙女實拍(2色)(S-L)【G027836C】",
								"rating": 0,
								"ratingCount": 0,
								"saleRank": 0
							}]
						}
					}, {
						"contentId": "000000015636",
						"contentType": "POINTS_EVENT",
						"contentSubType": "RaisePoint",
						"l1Categories": [152982775, 152982533, 152981801],
						"l2Categories": [152982567, 152982534, 152982776, 152982021, 979408410, 152981802],
						"l3Categories": [152996227, 152996226, 794023575, 152981803, 152981889, 152981844, 152981921, 152982036, 152982035, 152982789, 152982031, 152982051, 152996234, 2144442966, 152989348, 152981857, 152981879, 152982109, 152982028, 152984732, 152982067, 152982023, 794006517, 152982041, 152982816, 152982080],
						"tags": ["2倍送"],
						"storeId": "blueway",
						"time": "2017-07-17T03:00:00Z",
						"content": {
							"pointActivity": {
								"activityEndTime": "2017-08-01T02:59:59Z",
								"activityId": "000000015636",
								"activityStartTime": "2017-07-17T03:00:00Z",
								"createdTime": "2017-07-17T02:38:27Z",
								"imageUrl": "https://s.yimg.com/f/i/tw/mall/yps/store_reward_point_168_v2.jpg",
								"link": "https://tw.user.mall.yahoo.com/store_admin/view/pointPromo?act_id=000000015636&sid=blueway",
								"rule": 2,
								"storeId": "blueway",
								"subType": "RaisePoint",
								"title": "BLUEWAY★夏日嬉遊趣★全館點數雙倍贈!!",
								"updatedTime": "2017-07-17T02:38:27Z"
							}
						}
					}, {
						"contentId": "2194062",
						"contentType": "PROMOTION",
						"contentSubType": "AmountUnitConstrain",
						"l1Categories": [152981801],
						"l2Categories": [152982021, 152981802],
						"l3Categories": [794023575, 152981803, 152981857, 152981879, 152981889, 152981921, 152982028, 152982036, 152982035, 152982023, 152982041, 152982051, 152982080],
						"tags": ["折扣活動", "9折"],
						"storeId": "blueway",
						"time": "2017-07-17T03:00:00Z",
						"content": {
							"promotion": {
								"aggregateType": "NotAccumulated",
								"audienceType": "BasicPromo",
								"createdTime": "2017-07-17T02:42:09Z",
								"description": "Blueway涼夏震撼折扣季，新品限時9折人氣爆款即刻開搶，無論是甜美的女性必備款、還是男人的完美穿搭，通通一次買好買滿～～",
								"endTime": "2017-08-01T02:59:59Z",
								"groupType": "PartialProduct",
								"isWithPreviousConstrain": 0,
								"link": "https://tw.user.mall.yahoo.com/store_admin/view/amountPromo?promotion_id=2194062&sid=blueway",
								"presentType": "Percentage",
								"productLinkType": "Apply",
								"promotionDetailString": "滿件折扣活動，購物滿1件打9折。",
								"promotionId": "2194062",
								"promotionShortString": "滿1件9折",
								"promotionType": "AmountUnitConstrain",
								"promotionValue": 10,
								"startTime": "2017-07-17T03:00:00Z",
								"storeId": "blueway",
								"title": "BLUEWAY★夏日嬉遊趣★新品9折限定!",
								"updatedTime": "2017-07-17T03:00:18Z"
							},
							"products": [{
								"productId": "p0969107528795",
								"productName": "蕾絲抓破短褲(深藍) - BLUE WAY ET BOîTE 箱子",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/CPJqcf48MmbjFrQuLBc.xA--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0969107528795-item-4580xf3x1000x1000-m.jpg",
								"price": "2680.0",
								"saleRank": "0",
								"link": "https://tw.mall.yahoo.com/item/p0969107528795"
							}, {
								"productId": "p0969108529504",
								"productName": "經典牛仔短裙- BLUEWAY ET BOîTE 箱子",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/FoneU_WSLLoBKibSbU7VOw--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0969108529504-item-0807xf3x1000x1000-m.jpg",
								"price": "2680.0",
								"saleRank": "0",
								"link": "https://tw.mall.yahoo.com/item/p0969108529504"
							}, {
								"productId": "p0969108441588",
								"productName": "彈力俏皮短吊帶褲 -BLUEWAY ET BOiTE 箱子",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xvRruczMPVL204aTyvAXng--/dz02MDA7aD02MDA7cT04MTtmaT1maXQ7YXBwaWQ9eXR3bWFsbA--/http://imgcld.zenfs.com:80/ps_image_prod/item/p0969108441588-item-4316xf3x1000x1000-m.jpg",
								"price": "3280.0",
								"saleRank": "0",
								"link": "https://tw.mall.yahoo.com/item/p0969108441588"
							}]
						}
					}]
				}
			}
		}
	}
}
```
