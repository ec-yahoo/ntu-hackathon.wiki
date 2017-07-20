### Usage
Get top rank product for each category

### Table name
`ecstore.category.get_top_ranks`

### Sample Query
```yql
select * from ecstore.category.get_top_ranks" where format=json
```

### Sample response
https://partner.yql.yahoo.com/v1/public/yql?q=select%20*%20from%20ecstore.category.get_top_ranks&format=json

```json
{
	"query": {
		"count": 1,
		"created": "2017-07-17T08:41:26Z",
		"lang": "en-US",
		"results": {
			"Response": {
				"Status": "ok",
				"Result": {
					"duration": {
						"startTime": 1493568000,
						"endTime": 1494086400
					},
					"categories": [{
						"categoryName": "流行女裝熱銷榜",
						"storeRanks": [{
							"storeId": "miu-star",
							"storeName": "Miu-Star"
						}, {
							"storeId": "jacky5318",
							"storeName": "糖罐子"
						}, {
							"storeId": "lulus",
							"storeName": "LuLu’s"
						}, {
							"storeId": "pufii",
							"storeName": "PUFII"
						}, {
							"storeId": "obdesign",
							"storeName": "OB嚴選品牌旗艦店"
						}, {
							"storeId": "bigi0107888",
							"storeName": "Rainbow Shop"
						}, {
							"storeId": "mayuki0920",
							"storeName": "東京著衣"
						}, {
							"storeId": "queenshop",
							"storeName": "Queen shop"
						}, {
							"storeId": "basezoo",
							"storeName": "BASEZOO貝思奇"
						}, {
							"storeId": "joyce.shop",
							"storeName": "JOYCE SHOP"
						}, {
							"storeId": "eason",
							"storeName": "EASON SHOP"
						}, {
							"storeId": "bobo.",
							"storeName": "BOBO小中大尺碼"
						}, {
							"storeId": "bai",
							"storeName": "BAI e-shop"
						}, {
							"storeId": "aaa1219",
							"storeName": "shiny藍格子"
						}, {
							"storeId": "kemei",
							"storeName": "克妹Ke-Mei"
						}, {
							"storeId": "style9",
							"storeName": "PINK CHIC"
						}, {
							"storeId": "ifairies",
							"storeName": "i-fairies"
						}, {
							"storeId": "airspace",
							"storeName": "AIR SPACE"
						}, {
							"storeId": "catworldshop",
							"storeName": "Catworld"
						}, {
							"storeId": "applestarry",
							"storeName": "蘋果星沙"
						}, {
							"storeId": "alasha-mall",
							"storeName": "a la sha"
						}, {
							"storeId": "konen2",
							"storeName": "柯能時尚二店"
						}, {
							"storeId": "cynthiakorea",
							"storeName": "Cynthia Fashion"
						}, {
							"storeId": "iefashion",
							"storeName": "eFashion."
						}, {
							"storeId": "koreaq",
							"storeName": "Korea Q"
						}, {
							"storeId": "fiveminstw",
							"storeName": "Space Picnic"
						}],
						"productRanks": [{
							"rankStatus": "up",
							"product": {
								"productId": "p0084129086328",
								"productName": "MIUSTAR 清新可愛領小粉花刺繡棉質上衣(共2色)【NE1279RR】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/HRlnZZ5fekI4PhIJxAUT3Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084129086328-item-6316xf3x1000x1000-m.jpg",
								"saleRank7": 197,
								"price": 180,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084128587632",
								"productName": "MIUSTAR 正韓‧雙層喇叭袖下圓弧剪裁異材質霧面絲絨上衣(共2色)【NE1129RL】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/hAxnL9dsOMLtoILnaUfFKA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084128587632-item-1886xf3x0600x0600-m.jpg",
								"saleRank7": 179,
								"price": 275,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0462126420999",
								"productName": "LULUS-E任兩件298元/多款式襯墊小可愛-１２色  現+預【01080454】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/oMJoGdq1o.iRFXtW3t59gQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0462126420999-item-9558xf3x0600x0600-m.jpg",
								"saleRank7": 177,
								"price": 149,
								"store": {
									"storeId": "lulus",
									"storeName": "LuLu’s"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084127999134",
								"productName": "MIUSTAR 韓國甜美荷葉袖前V造型雪紡上衣(共3色)【NE1059LG】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/HbwV_iE9T4IfN_m5.yfAuQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084127999134-item-0398xf3x0600x0600-m.jpg",
								"saleRank7": 168,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084126826296",
								"productName": "MIUSTAR 多色質感小立領開襟襯衫(共6色)【ND3776LS】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/infM7Pvt.X.Y9sYEW8GNUQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126826296-item-3459xf3x0600x0600-m.jpg",
								"saleRank7": 135,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0462124585737",
								"productName": "LULUS-G任兩件250元/G-自訂款-羅紋合身T恤-１９色  現+預【01015075】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xtwPAjq9IJKBPPiC5r3ZGw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0462124585737-item-4097xf3x0600x0600-m.jpg",
								"saleRank7": 127,
								"price": 125,
								"store": {
									"storeId": "lulus",
									"storeName": "LuLu’s"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084123679328",
								"productName": "《春裝上市》MIUSTAR 正韓．單邊肩帶口袋寬版棉質上衣(共4色)【NE0203PG】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/325PVXCgi4HN.YbLP0Hrlg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084123679328-item-7579xf3x0600x0600-m.jpg",
								"saleRank7": 120,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0000127924913",
								"productName": "老闆訂錯價!!!【五折價$199】糖罐子條紋排釦接布上衣→預購【E42758】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/uEw29o5JjcyouFBFUkMtWg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000127924913-item-3965xf3x0600x0600-m.jpg",
								"saleRank7": 118,
								"price": 199,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084124132822",
								"productName": "＜春裝上市＞MIUSTAR 正韓‧水洗棉後印字V領單口袋短袖上衣(共4色)【NE0255RE】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ejwjyI87bnU1MK8xt5U6gg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084124132822-item-8330xf3x0600x0600-m.jpg",
								"saleRank7": 116,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084123679333",
								"productName": "！2/3號後出貨款！《春裝上市》MIUSTAR 雙V領文青粗細條混棉麻上衣(共4色)【ND2565LS】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/XtT04dsQt2rVEAQKDsJ.fA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084123679333-item-7969xf3x0600x0600-m.jpg",
								"saleRank7": 111,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0462124154302",
								"productName": "LULUS-L任兩件290元/圓領素面水洗T恤１５色  現+預【01016279】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/7FynHUrpgQ7IXbg_pSerZg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0462124154302-item-5684xf3x0600x0600-m.jpg",
								"saleRank7": 106,
								"price": 145,
								"store": {
									"storeId": "lulus",
									"storeName": "LuLu’s"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084125361336",
								"productName": "＜春裝上市＞MIUSTAR 正韓‧海軍條紋寬鬆條紋棉質上衣(共4色)【ND0259PG】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ebsEiAEQdmBYWcTmwdT1MQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084125361336-item-8824xf3x1000x1000-m.jpg",
								"saleRank7": 97,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0084129087378",
								"productName": "MIUSTAR 專櫃質感領圓環鍊條喇叭袖雪紡上衣(共4色)【NE1307SR】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/wcWlqCWSNmuG81B9uiUxVQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084129087378-item-2825xf3x0600x0600-m.jpg",
								"saleRank7": 96,
								"price": 210,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084127415485",
								"productName": "MIUSTAR 正韓‧領口小黃花刺繡荷葉袖棉質上衣(共2色)【NE0917SX】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/cK5og1NSMIEi.g0cdueYJg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084127415485-item-0093xf3x0600x0600-m.jpg",
								"saleRank7": 93,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084130337691",
								"productName": "MIUSTAR 韓國玫瑰/太陽花刺繡荷葉綁結領雪紡上衣(共2色)【NE1661PW】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/aJM2KM3yb.TDC.Oa8G4N8A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084130337691-item-5801xf3x1000x1000-m.jpg",
								"saleRank7": 92,
								"price": 240,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084129087411",
								"productName": "MIUSTAR 韓國雙層立領露肩荷葉袖雪紡上衣(共2色)【NE1376PW】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xrNo34GF7wAIqAU6.gZHPw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084129087411-item-5741xf3x1000x1000-m.jpg",
								"saleRank7": 89,
								"price": 225,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084126815913",
								"productName": "MIUSTAR 兩件式！細肩棉質背心+V領下抓皺雪紡上衣(共3色)【NE0734LS】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/wolyrlbFseejBFvlBgF6CQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126815913-item-3872xf3x0600x0600-m.jpg",
								"saleRank7": 86,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084125361402",
								"productName": "＜春裝上市＞MIUSTAR 休閒氣質肩膀蕾絲拼接條紋上衣(共2色)【ND1566RR】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/3x2qTW1dBP1r.EMFss6fqA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084125361402-item-7420xf3x1000x1000-m.jpg",
								"saleRank7": 85,
								"price": 180,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084129086319",
								"productName": "MIUSTAR 性感透膚肩網紗拼接竹節棉上衣(共2色)【NE1276RR】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/hJ2qkg_CXSFpCroDmSSSLw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084129086319-item-9104xf3x1000x1000-m.jpg",
								"saleRank7": 84,
								"price": 180,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0919109119421",
								"productName": "GILDAN經銷商 素T 短T 女版T 美國棉 圓領素面T恤 內搭 76000L型【GD76000L】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/3gLXP51EgJvaU4ybFg0MwA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0919109119421-item-3320xf3x0500x0500-m.jpg",
								"saleRank7": 83,
								"price": 200,
								"store": {
									"storeId": "bestshop",
									"storeName": "BESTshop"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084126826340",
								"productName": "MIUSTAR 半開襟小V領短袖寬版竹節棉質上衣(共5色)【ND0297RE】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/22GdECdKFd8hJi8wLygTjg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126826340-item-3149xf3x0600x0600-m.jpg",
								"saleRank7": 82,
								"price": 180,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084130956199",
								"productName": "MIUSTAR 正韓‧甜美百搭挺版荷葉袖棉質上衣(共4色)【NE1725RE】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/5LNh7lOWxVoegCB7Sm.pnw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084130956199-item-7250xf3x1000x1000-m.jpg",
								"saleRank7": 82,
								"price": 230,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0000127305447",
								"productName": "老闆訂錯價!!!【五折價$199】糖罐子韓品‧條紋蕾絲袖後綁結上衣→預購【E43115】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/fLBvSUd_18KXrsl0C68mpQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000127305447-item-2213xf3x0600x0600-m.jpg",
								"saleRank7": 81,
								"price": 199,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0000128588648",
								"productName": "【五折價$225】糖罐子韓品‧純色飛鼠袖開衩上衣→預購【E43332】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/CqD_iheDKdwkeZopcoPTHA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000128588648-item-2778xf3x0600x0600-m.jpg",
								"saleRank7": 80,
								"price": 225,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0940127363129",
								"productName": "[專區第二件5折] 短袖棉T-紅唇短髮女孩(2色)-貝思奇",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/mxIOv9LEI62kYEmu3VDtWA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0940127363129-item-1882xf3x0600x0600-m.jpg",
								"saleRank7": 78,
								"price": 293,
								"store": {
									"storeId": "basezoo",
									"storeName": "BASEZOO貝思奇"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084126815888",
								"productName": "MIUSTAR 正韓‧水洗雙X車線側開衩寬版短袖棉質上衣(共5色)【NE0496RE】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/OddIkZ_NHzYN8Ps0vI1aTQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126815888-item-9079xf3x1000x1000-m.jpg",
								"saleRank7": 77,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084124132689",
								"productName": "＜春裝上市＞MIUSTAR 正韓‧三隻面具男撐傘刺繡棉質上衣(共2色)【NE0317PG】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/NbE.GGhNKdWlx5BBPzsYSg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084124132689-item-5568xf3x0600x0600-m.jpg",
								"saleRank7": 74,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0000126721702",
								"productName": "老闆訂錯價!!!【五折價$199】糖罐子韓品‧洞洞緹花壓紋上衣→預購【E43099】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/L6QxI61mJX_jUxzHFlydaA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000126721702-item-3592xf3x0600x0600-m.jpg",
								"saleRank7": 71,
								"price": 199,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084125361362",
								"productName": "＜春裝上市＞MIUSTAR 正韓‧驚訝松鼠刺繡條紋棉質上衣(共2色)【ND0922PG】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/qgKbPyZ_BIo1rBP9qer.aA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084125361362-item-0720xf3x1000x1000-m.jpg",
								"saleRank7": 71,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0940129598708",
								"productName": "[任二入495] 素T棉T-小立領素面(S-XL-6色)-貝思奇",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/0U.qwXXbpsrX_dfDh4gwfg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0940129598708-item-8016xf3x1000x1000-m.jpg",
								"saleRank7": 70,
								"price": 248,
								"store": {
									"storeId": "basezoo",
									"storeName": "BASEZOO貝思奇"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0000127907798",
								"productName": "【五折價$199】糖罐子配色橫條紋襯衫→預購【E43263】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/o6.6Q09UmJaS.FpGW22BYQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000127907798-item-9497xf3x0600x0600-m.jpg",
								"saleRank7": 69,
								"price": 199,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084126273865",
								"productName": "MIUSTAR 雙層荷葉雪紡袖竹節棉質上衣(共2色)【NE0505RR】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/rP709UdX8oqH04mSAsnxIQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126273865-item-5001xf3x1000x1000-m.jpg",
								"saleRank7": 69,
								"price": 180,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084127415634",
								"productName": "MIUSTAR 多色彩條微寬版圓領柔軟棉質上衣(共6色)【NE0784ES】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/K.L4daCrMC7oJ_aVKMQAog--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084127415634-item-9485xf3x0600x0600-m.jpg",
								"saleRank7": 69,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084105077535",
								"productName": "MIUSTAR 玩轉穿搭！繽紛多色背心(共42色)【NTA0025RE】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/PKz6PbN6gvDTXsPgtNZ2TA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084105077535-item-1843xf3x0500x0500-m.jpg",
								"saleRank7": 66,
								"price": 125,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084124132790",
								"productName": "＜春裝上市＞MIUSTAR 正韓‧泡泡卡通四種表情棉質上衣(共4色)【NE0341PG】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/rz7V_nGkxiRSz7ACnzVtDQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084124132790-item-7611xf3x1000x1000-m.jpg",
								"saleRank7": 66,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0960130055590",
								"productName": "a la sha  Qummi Q咪貓拍照短袖上衣",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/QKQl.1oSAsA4E7g2SKlbHA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0960130055590-item-0181xf3x0600x0600-m.jpg",
								"saleRank7": 66,
								"price": 981,
								"store": {
									"storeId": "alasha-mall",
									"storeName": "a la sha"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084125361408",
								"productName": "＜春裝上市＞MIUSTAR 前後雙V領條紋彈力棉質上衣(共2色)【ND0985RR】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/LY0rRpJ3wm7EiCk6pg0nmg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084125361408-item-6065xf3x1000x1000-m.jpg",
								"saleRank7": 65,
								"price": 180,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0000127303839",
								"productName": "糖罐子＊原價280 特價188＊貓頭鷹反釦上衣→預購【E43069】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/pfXToDhxHy0QQR9wjmF3uA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000127303839-item-0627xf3x0600x0600-m.jpg",
								"saleRank7": 63,
								"price": 188,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084126826348",
								"productName": "MIUSTAR 寬鬆版型連袖條紋棉質上衣(共3色)【ND0337RE】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/onMkue3ZU8QxZ.lP7BmYjA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126826348-item-4060xf3x0600x0600-m.jpg",
								"saleRank7": 63,
								"price": 180,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p008499058810",
								"productName": "MIUSTAR 百搭素面大V領親膚棉質上衣(共6色)【ND0613RE】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/.q2zP9A4PCNkfa7JjNDLWg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p008499058810-item-2428xf3x0600x0600-m.jpg",
								"saleRank7": 61,
								"price": 125,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084128587360",
								"productName": "MIUSTAR 氣質優雅前後V領肩鬆緊荷葉袖雪紡上衣(共4色)【NE1220GW】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/koNI7fC19L6k4zOzIR1DMQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084128587360-item-0678xf3x1000x1000-m.jpg",
								"saleRank7": 60,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0144122405010",
								"productName": "PUFII-保暖上衣 V領蕾絲袖加絨內刷毛保暖上衣發熱衣-  1229 現+預 冬【ZP11907】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/9_5s0rdT83quG3nvbAnTCQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0144122405010-item-6948xf3x0600x0600-m.jpg",
								"saleRank7": 58,
								"price": 240,
								"store": {
									"storeId": "pufii",
									"storeName": "PUFII"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0940127363050",
								"productName": "[專區第二件5折] 短袖棉T-復古-貝果印圖(2色)-貝思奇",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/4smcGtoaCip_4rEMI7_WTQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0940127363050-item-7172xf3x1000x1000-m.jpg",
								"saleRank7": 58,
								"price": 300,
								"store": {
									"storeId": "basezoo",
									"storeName": "BASEZOO貝思奇"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0462124154235",
								"productName": "LULUS-I任兩件298元/自訂款-前短後長側開叉圓領T恤-９色  現+預【01016300】",
								"largeMainImageUrl": "",
								"saleRank7": 57,
								"price": 0,
								"store": {
									"storeId": "lulus",
									"storeName": "LuLu’s"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084123679591",
								"productName": "《春裝上市》MIUSTAR 正韓．寬鬆小V領圓擺雲彩混色棉質上衣(共2色)【NE0122RR】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Vsuy4HS5p7n1w1WW8wj9WQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084123679591-item-0890xf3x1000x1000-m.jpg",
								"saleRank7": 56,
								"price": 194,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084126826416",
								"productName": "MIUSTAR  撞色滾條反摺袖磨砂棉質上衣(共2色)【ND1036SC】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/nS6eAPo1hzSgpgvXiG1oAA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126826416-item-1461xf3x1000x1000-m.jpg",
								"saleRank7": 56,
								"price": 249,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084124132826",
								"productName": "＜春裝上市＞MIUSTAR  兩件式！條紋細肩背心+開襟V領棉麻上衣(共2色)【NE0292LS】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/3pMFb7ipoFs_a.pZrzsGSw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084124132826-item-5560xf3x0600x0600-m.jpg",
								"saleRank7": 55,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0144125972177",
								"productName": "春裝上市★PUFII-T恤 正韓圓領小口袋竹節棉短袖素T恤上衣 9色-  0303 現+預 春【CP12112】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/KJhaYTZxgrAhFjLJHUpKZg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0144125972177-item-7920xf3x0600x0600-m.jpg",
								"saleRank7": 55,
								"price": 185,
								"store": {
									"storeId": "pufii",
									"storeName": "PUFII"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0940129598684",
								"productName": "[專區第二件5折] 短袖棉T-小孩喝汽水印圖(2色)-貝思奇",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/vU7Ikg9MfcjNjRmfVee31g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0940129598684-item-1179xf3x1000x1000-m.jpg",
								"saleRank7": 55,
								"price": 293,
								"store": {
									"storeId": "basezoo",
									"storeName": "BASEZOO貝思奇"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0144119875565",
								"productName": "寬褲 正韓幾何腰帶寬褲 2色 - PUFII 1124 現+預 冬【CP11658】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ENpCdMtPCvaOJjZ3bmlneQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0144119875565-item-5500xf3x0600x0600-m.jpg",
								"saleRank7": 133,
								"price": 235,
								"store": {
									"storeId": "pufii",
									"storeName": "PUFII"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084126273602",
								"productName": "MIUSTAR 蕾絲/素面立體罩杯平口小可愛(共4色)【ND3278GW】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/cEpk44JaTdSJiP.RuvMRjg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126273602-item-4399xf3x0600x0600-m.jpg",
								"saleRank7": 124,
								"price": 125,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0964128029401",
								"productName": "背心 盾牌後交叉短版背心上衣 - PINK CHIC",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xOLf2D8Ss3RfCcy7_uW51g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0964128029401-item-1522xf3x0600x0600-m.jpg",
								"saleRank7": 90,
								"price": 107,
								"store": {
									"storeId": "style9",
									"storeName": "PINK CHIC"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084126826449",
								"productName": "MIUSTAR 雙細肩帶彈性蕾絲罩杯式小可愛(共2色)【NTA026RE】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/prs3TSD470zwOk6tmuZhtw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126826449-item-4120xf3x0600x0600-m.jpg",
								"saleRank7": 79,
								"price": 125,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084126273780",
								"productName": "MIUSTAR 基本款附透明肩帶後扣式小可愛(共2色)【ND2611GW】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/oyfzHLfJs9h7T8wt8LnZGg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126273780-item-5990xf3x1000x1000-m.jpg",
								"saleRank7": 78,
								"price": 100,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0000124000990",
								"productName": "【五折價$199】糖罐子百褶雪紡裙長版背心→預購【E42349】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/NKtRx3OZGnRGPo99QqQKfQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000124000990-item-4364xf3x0600x0600-m.jpg",
								"saleRank7": 50,
								"price": 199,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0668123858828",
								"productName": "Ｑｕｅｅｎ Ｓｈｏｐ【01041470】U領合身背心 五色售＊預購＊",
								"largeMainImageUrl": "",
								"saleRank7": 39,
								"price": 0,
								"store": {
									"storeId": "queenshop",
									"storeName": "Queen shop"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084105077563",
								"productName": "MIUSTAR 百搭彈力棉質雙U長版背心(共22色)【NTA010RE】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/a3hIMrXnsEvToNtULzxrFw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084105077563-item-4454xf3x0500x0500-m.jpg",
								"saleRank7": 35,
								"price": 125,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0000126305269",
								"productName": "糖罐子＊原價350 特價199＊純色下襬拼接細肩背心→預購【E36326】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ldszOTpdyUOjG_rNOHTF5A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000126305269-item-2056xf3x0600x0600-m.jpg",
								"saleRank7": 32,
								"price": 199,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0144116426326",
								"productName": "長裙 坑條加厚高開衩綁繩針織長裙 3色 - PUFII 1013 現+預 秋【CP11311】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Sd7bYViGqNUN6IVbNkDDJw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0144116426326-item-9073xf3x0600x0600-m.jpg",
								"saleRank7": 32,
								"price": 240,
								"store": {
									"storeId": "pufii",
									"storeName": "PUFII"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0964128686577",
								"productName": "背心 撞色坑條顯胸細肩帶貼身顯瘦針織背心無袖上衣 - PINK CHIC",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/f40C8qimwt9EzyVvrfUyJA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0964128686577-item-5127xf3x0600x0600-m.jpg",
								"saleRank7": 31,
								"price": 99,
								"store": {
									"storeId": "style9",
									"storeName": "PINK CHIC"
								}
							}
						}]
					}, {
						"categoryName": "流行女鞋熱銷榜",
						"storeRanks": [{
							"storeId": "papora",
							"storeName": "PAPORA"
						}, {
							"storeId": "baibeauty",
							"storeName": "白鳥麗子"
						}, {
							"storeId": "sandaru",
							"storeName": "山打努 SANDARU"
						}, {
							"storeId": "fmshoes",
							"storeName": "fmshoes"
						}, {
							"storeId": "hutuscobbler",
							"storeName": "糊塗鞋匠鞋材"
						}, {
							"storeId": "amaystyle",
							"storeName": "艾美時尚(A-May Style)"
						}, {
							"storeId": "familyshoes",
							"storeName": "鞋全家福購物網"
						}, {
							"storeId": "bigi0107888",
							"storeName": "Rainbow Shop"
						}, {
							"storeId": "dafshoes",
							"storeName": "D+AF"
						}, {
							"storeId": "shoesclub",
							"storeName": "鞋鞋俱樂部Shoes Club"
						}, {
							"storeId": "miu-star",
							"storeName": "Miu-Star"
						}, {
							"storeId": "newxcang971018",
							"storeName": "香榭精品"
						}, {
							"storeId": "mashoes",
							"storeName": "MA女鞋專賣店"
						}, {
							"storeId": "gioshoes",
							"storeName": "PLAYBOY.Disney"
						}, {
							"storeId": "saba",
							"storeName": "莎芭"
						}, {
							"storeId": "daiso",
							"storeName": "DAISO大創線上購物"
						}, {
							"storeId": "bonjour",
							"storeName": "Bonjour"
						}, {
							"storeId": "sdshoes",
							"storeName": "SD韓美鞋"
						}, {
							"storeId": "dl168",
							"storeName": "丁果DingleLingle"
						}, {
							"storeId": "cheerup",
							"storeName": "鵲兒 cheers"
						}, {
							"storeId": "pufii",
							"storeName": "PUFII"
						}, {
							"storeId": "bubblenara168",
							"storeName": "波波娜拉Bubble Nara"
						}, {
							"storeId": "ovan",
							"storeName": "59鞋廊"
						}, {
							"storeId": "kirakira",
							"storeName": "kirakira"
						}, {
							"storeId": "dr.shoes",
							"storeName": "鞋博士嚴選鞋材"
						}, {
							"storeId": "ballerina",
							"storeName": "Ballerina 芭蕾伶娜"
						}],
						"productRanks": [{
							"rankStatus": "up",
							"product": {
								"productId": "p0325107760822",
								"productName": "24hr快速出貨．PAPORA涼鞋．露趾寬板帶低跟涼鞋【K1906】灰/白二色",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/T3Zw1mNyGJc_DpJMiKwFHA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0325107760822-item-6866xf3x0600x0600-m.jpg",
								"saleRank7": 81,
								"price": 388,
								"store": {
									"storeId": "papora",
									"storeName": "PAPORA"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0325111141655",
								"productName": "PAPORA休閒鞋．韓國時尚經典不敗款休閒小白鞋帆布鞋【KC030】白色",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/beXoCZvhU7GK5Z5iQXAjIg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0325111141655-item-6212xf3x0600x0600-m.jpg",
								"saleRank7": 67,
								"price": 299,
								"store": {
									"storeId": "papora",
									"storeName": "PAPORA"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0084130337190",
								"productName": "MIUSTAR 輕量皮革交叉金屬扣環涼鞋(共2色，22.5-25)【NE1684ZP】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/UixV8OS5QUOOW7w5T0s87g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084130337190-item-4349xf3x1000x1000-m.jpg",
								"saleRank7": 58,
								"price": 299,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084127422690",
								"productName": "MIUSTAR 專櫃高品質輕型足弓包覆防水防滑拖鞋(共4色，36-39)【NE0760ZP】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/hWVjGae.8OICDacXgo4JRQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084127422690-item-1802xf3x1000x1000-m.jpg",
								"saleRank7": 57,
								"price": 299,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0510114257817",
								"productName": "懶人鞋．牛仔抽鬚百搭休閒鞋．白鳥麗子",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/kgDFTbgzF.HyxzOyVuDuDg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0510114257817-item-3845xf3x0500x0500-m.jpg",
								"saleRank7": 57,
								"price": 289,
								"store": {
									"storeId": "baibeauty",
									"storeName": "白鳥麗子"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0112121715837",
								"productName": "(限時↘結帳後980元)BONJOUR超好搭2WAY懶人鞋☆磨腳Out真皮休閒平底鞋| C.2色",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/KC7CjwwxsKLjNdSlGZ6u7w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0112121715837-item-6530xf3x0500x0500-m.jpg",
								"saleRank7": 41,
								"price": 980,
								"store": {
									"storeId": "bonjour",
									"storeName": "Bonjour"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0984125489750",
								"productName": "超防水輕質舒適拖鞋-C-Rainbow【A210582】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/d_ChWLgqoBmbCLuoNhKv0A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0984125489750-item-0063xf3x0500x0500-m.jpg",
								"saleRank7": 40,
								"price": 299,
								"store": {
									"storeId": "bigi0107888",
									"storeName": "Rainbow Shop"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0084128587460",
								"productName": "MIUSTAR 一字寬版彈性帶撞色平底涼鞋(共3色，22.5-25)【NE1236ZP】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/wfefTdt9pRl.n9bNnnakpQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084128587460-item-8635xf3x1000x1000-m.jpg",
								"saleRank7": 35,
								"price": 299,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p032887706334",
								"productName": "現貨♥休閒交叉繫帶帆布平底鞋(7色任選)(任選即贈EVAS保濕泡泡潔顏乳)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/YSTJsfkzMUllcxHNKVWbSg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p032887706334-item-3852xf3x0500x0500-m.jpg",
								"saleRank7": 27,
								"price": 185,
								"store": {
									"storeId": "t-singmarket",
									"storeName": "T-sing Market"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0177123982870",
								"productName": "休閒鞋 韓系質感懶人休閒鞋 P-96",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/3Wml2o7w3aNEMkkAIGpKZA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0177123982870-item-3469xf3x0600x0600-m.jpg",
								"saleRank7": 24,
								"price": 399,
								"store": {
									"storeId": "pklshop",
									"storeName": "尚美優品"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0325118665249",
								"productName": "PAPORA帆布鞋．男女尺碼經典基本款綁帶帆布鞋【KA716B479】黑/藍/白/紅．女生36~39號．男生40~44號",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/TpigtDn8_.xK23u.ErtEuQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0325118665249-item-3057xf3x0600x0600-m.jpg",
								"saleRank7": 23,
								"price": 199,
								"store": {
									"storeId": "papora",
									"storeName": "PAPORA"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0144126336888",
								"productName": "春裝上市★PUFII-涼鞋 一字露腳趾繞踝麂皮粗跟涼鞋 4色-  0309 現+預 春【CP12167】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/bWy7pI3QS84hRNRW6fzacQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0144126336888-item-4707xf3x0600x0600-m.jpg",
								"saleRank7": 22,
								"price": 345,
								"store": {
									"storeId": "pufii",
									"storeName": "PUFII"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0325110969951",
								"productName": "PAPORAEP涼鞋．仿麂皮流蘇造型黏帶設計厚底涼鞋【K5157】米/卡其二色",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Uv1MtxBRUBJXexjrhnGNmQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0325110969951-item-3028xf3x0600x0600-m.jpg",
								"saleRank7": 22,
								"price": 388,
								"store": {
									"storeId": "papora",
									"storeName": "PAPORA"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0325125330965",
								"productName": "PAPORA休閒鞋．流行牛仔布健走休閒鞋【KA18】黑/白(售完不補)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/6hOLe0umioZcZLRz_HcJDA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0325125330965-item-2131xf3x0600x0600-m.jpg",
								"saleRank7": 22,
								"price": 98,
								"store": {
									"storeId": "papora",
									"storeName": "PAPORA"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0112107604635",
								"productName": "(限時↘結帳後980元)BONJOUR去旅行裸足休閒鞋☆0.3cm超薄真皮平底鞋Socks shoes | C. (8色)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/JDFhy0vUqJnXDF565LMgoQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0112107604635-item-9821xf3x0500x0500-m.jpg",
								"saleRank7": 21,
								"price": 980,
								"store": {
									"storeId": "bonjour",
									"storeName": "Bonjour"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p011284163516",
								"productName": "(新品特價8/19~8/26限時899元)BONJOUR萊卡懶人鞋☆2Way防磨腳拼接休閒鞋Lycra shoes | C.(11色)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/MeZXScGDu6CMwm4sBqpF4w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p011284163516-item-5905xf3x0500x0500-m.jpg",
								"saleRank7": 21,
								"price": 918,
								"store": {
									"storeId": "bonjour",
									"storeName": "Bonjour"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0141113482624",
								"productName": "Timberland 女款小麥黃大理花布面反折靴",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/1DjdILz5rmw5G6SzpDjb2w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0141113482624-item-1853xf3x0600x0600-m.jpg",
								"saleRank7": 20,
								"price": 2888,
								"store": {
									"storeId": "timberland",
									"storeName": "Timberland"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0984125488305",
								"productName": "氣質流蘇休閒鞋-C-Rainbow【A661585】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/2OSmeq93HT6Dv8TS_WmWgw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0984125488305-item-9810xf3x0500x0500-m.jpg",
								"saleRank7": 19,
								"price": 350,
								"store": {
									"storeId": "bigi0107888",
									"storeName": "Rainbow Shop"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0309125738345",
								"productName": "兩穿懶人鞋 寬版金扣方頭紳士鞋- 山打努SANDARU【1011288#46】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/CIPpBlcQ4AaJp3Jivg0HmQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0309125738345-item-7333xf3x0600x0600-m.jpg",
								"saleRank7": 19,
								"price": 299,
								"store": {
									"storeId": "sandaru",
									"storeName": "山打努 SANDARU"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0984126389304",
								"productName": "韓系金屬方釦造型樂福鞋-E-Rainbow【A612885】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Wk4YssDzXPeThBI3ckTZVQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0984126389304-item-8954xf3x0500x0500-m.jpg",
								"saleRank7": 19,
								"price": 350,
								"store": {
									"storeId": "bigi0107888",
									"storeName": "Rainbow Shop"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p011287502749",
								"productName": "BONJOUR☆超穩!天生模豆6cm彈力靜音高跟鞋(深色)Model Shoes | C. (7色)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/iTzKNfa6kcbizxZnCdnp2A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p011287502749-item-0259xf3x0500x0500-m.jpg",
								"saleRank7": 19,
								"price": 918,
								"store": {
									"storeId": "bonjour",
									"storeName": "Bonjour"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p012183336347",
								"productName": "PLAYBOY 熱情仲夏~立體兔頭紋路夾腳海灘拖鞋(粉灰)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/LRprfJkuuF0PLAfM_rkcAA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p012183336347-item-5526xf3x0500x0500-m.jpg",
								"saleRank7": 18,
								"price": 290,
								"store": {
									"storeId": "gioshoes",
									"storeName": "PLAYBOY.Disney"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0984128657222",
								"productName": "唯美雙釦帶麂皮平底涼鞋-M-Rainbow【A6N4789】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/dqHxVt3cZn1Pbs.6FILf7A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0984128657222-item-2328xf3x0500x0500-m.jpg",
								"saleRank7": 18,
								"price": 350,
								"store": {
									"storeId": "bigi0107888",
									"storeName": "Rainbow Shop"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0363128029035",
								"productName": "休閒鞋 懶人鞋 一腳蹬懶人鞋韓版平底休閒鞋 單鞋牛仔帆帆布鞋  學生",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/R1tyLxzXkOY_cYr_wqifQA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0363128029035-item-0253xf3x0800x0800-m.jpg",
								"saleRank7": 18,
								"price": 199,
								"store": {
									"storeId": "turnhow98",
									"storeName": "紐約周"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0722121300856",
								"productName": "飛行外套 羅紋立領拼接厚鋪棉防風夾克-BAi白媽媽【256946】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/m_HFspdM3MB30jX5fXVV0Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0722121300856-item-1038xf3x0600x0600-m.jpg",
								"saleRank7": 18,
								"price": 240,
								"store": {
									"storeId": "bai",
									"storeName": "BAI e-shop"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0919127700441",
								"productName": "懶人鞋 休閒鞋 韓國 AKIII 帆布鞋 厚底懶人鞋【COZ-P】現貨+預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/yiP30Vxz0dxQbmctf_LgPA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0919127700441-item-6551xf3x0500x0500-m.jpg",
								"saleRank7": 18,
								"price": 2030,
								"store": {
									"storeId": "bestshop",
									"storeName": "BESTshop"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0984101420183",
								"productName": "美人系繞踝低跟鞋-J-Rainbow Shop【A651385】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Vc3Q8h413zvIIwtynogYCA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0984101420183-item-5746xf3x0500x0500-m.jpg",
								"saleRank7": 17,
								"price": 350,
								"store": {
									"storeId": "bigi0107888",
									"storeName": "Rainbow Shop"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0084130338264",
								"productName": "MIUSTAR 麂皮I字寬帶流蘇厚底拖鞋(共3色，35-39)【NE1682ZP】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/QXav6KB_7IpZ5DodpSOTgQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084130338264-item-2212xf3x0500x0500-m.jpg",
								"saleRank7": 17,
								"price": 499,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0144129796299",
								"productName": "PUFII-平底鞋 純白綁帶皮製休閒球鞋布鞋小白鞋- 0420 現+預 春【CP12543】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/nMrQXgg2.P3wYDktNtrHzA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0144129796299-item-1158xf3x0600x0600-m.jpg",
								"saleRank7": 17,
								"price": 299,
								"store": {
									"storeId": "pufii",
									"storeName": "PUFII"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p027396013535",
								"productName": "N字鞋  拼色透氣低幫男女學生休閑運動鞋 DK STORE",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/4rxzrIjpyo16bFYWADuV9w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p027396013535-item-1451xf3x0550x0550-m.jpg",
								"saleRank7": 17,
								"price": 580,
								"store": {
									"storeId": "8608",
									"storeName": "DK STORE"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0325112166627",
								"productName": "PAPORA休閒帆布鞋．全民最愛時尚經典不敗款休閒厚底帆布鞋【K8091】黑/白二色",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/skfPB0EkwVjmMy1iKhj3FA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0325112166627-item-4580xf3x0600x0600-m.jpg",
								"saleRank7": 17,
								"price": 329,
								"store": {
									"storeId": "papora",
									"storeName": "PAPORA"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0325121653320",
								"productName": "平底鞋‧素色絨面木跟實搭平底鞋包鞋【KY404】黑色/灰色",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/.h4jYgUOwFEB0Ovb3cOfFw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0325121653320-item-9499xf3x0600x0600-m.jpg",
								"saleRank7": 16,
								"price": 199,
								"store": {
									"storeId": "papora",
									"storeName": "PAPORA"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0984128661009",
								"productName": "皮質流蘇厚底休閒鞋-M-Rainbow【A632585】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/EEm0VgbwXvki3ic1SeM2zg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0984128661009-item-2717xf3x0500x0500-m.jpg",
								"saleRank7": 16,
								"price": 350,
								"store": {
									"storeId": "bigi0107888",
									"storeName": "Rainbow Shop"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p030986830838",
								"productName": "跟鞋 尖頭繞踝後包中跟鞋- 山打努SANDARU【107H503#46】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/oMd.sl3VjKu1FHmpZqv.yw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p030986830838-item-7667xf3x0600x0600-m.jpg",
								"saleRank7": 15,
								"price": 299,
								"store": {
									"storeId": "sandaru",
									"storeName": "山打努 SANDARU"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0325126542606",
								"productName": "跟鞋‧上班族最愛百搭絨面圓頭跟鞋【K6010-2】黑/杏",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/QQHqMzqsdKKqn3cGO2IE4Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0325126542606-item-2095xf3x0600x0600-m.jpg",
								"saleRank7": 15,
								"price": 199,
								"store": {
									"storeId": "papora",
									"storeName": "PAPORA"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0510101597746",
								"productName": "寬版編織休閒涼鞋拖鞋．白鳥麗子",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/zn_kd2e1YyD0gtGhhss5aQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0510101597746-item-8979xf3x0500x0500-m.jpg",
								"saleRank7": 15,
								"price": 289,
								"store": {
									"storeId": "baibeauty",
									"storeName": "白鳥麗子"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0141116758684",
								"productName": "Timberland 女款深褐色正絨面皮革搭夜光鞋領低筒靴",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Fal2rMMJDdLfO9N1LjVENQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0141116758684-item-1799xf3x0650x0650-m.jpg",
								"saleRank7": 15,
								"price": 2888,
								"store": {
									"storeId": "timberland",
									"storeName": "Timberland"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0510126263308",
								"productName": "高跟鞋．春夏新品一字扣珍珠時尚高跟鞋．白鳥麗子",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/A9AOWfzSwne23IBH_UAtIA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0510126263308-item-1870xf3x0500x0500-m.jpg",
								"saleRank7": 14,
								"price": 369,
								"store": {
									"storeId": "baibeauty",
									"storeName": "白鳥麗子"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0556126442738",
								"productName": "[指定79折專區] 舒適首選車線鬆緊豆豆鞋包鞋(36-40)-2色 蘋果星沙",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/a9Ox72_7lZsMRehSMd8IfA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0556126442738-item-9135xf3x0600x0600-m.jpg",
								"saleRank7": 14,
								"price": 530,
								"store": {
									"storeId": "applestarry",
									"storeName": "蘋果星沙"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0635126723316",
								"productName": "D+AF 舒適主打．MIT素面加厚底休閒懶人鞋＊白",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/8x81UotBE.s.wZ4wHW85YA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0635126723316-item-6200xf3x0500x0500-m.jpg",
								"saleRank7": 14,
								"price": 702,
								"store": {
									"storeId": "dafshoes",
									"storeName": "D+AF"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0309128820258",
								"productName": "小白鞋 配色三版魔鬼氈休閒鞋- 山打努SANDARU【107B906#46】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/5N0LEiLClW8MnpX57rkclQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0309128820258-item-0415xf3x0600x0600-m.jpg",
								"saleRank7": 13,
								"price": 299,
								"store": {
									"storeId": "sandaru",
									"storeName": "山打努 SANDARU"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0685117962558",
								"productName": "懶人鞋【6393】春秋純色休閒女鞋韓版平底單鞋黑色潮淺口學生鞋懶人鞋",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/oxfDyY3zoDJcvH.aPIQNQw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0685117962558-item-1036xf3x0400x0400-m.jpg",
								"saleRank7": 13,
								"price": 179,
								"store": {
									"storeId": "konen2",
									"storeName": "柯能時尚二店"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0121120821915",
								"productName": "懶人鞋 DISNEY 滿滿 米奇百搭-藍",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/YQQuAGn8Frbd94XifAcB3Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0121120821915-item-0536xf3x0500x0500-m.jpg",
								"saleRank7": 13,
								"price": 356,
								"store": {
									"storeId": "gioshoes",
									"storeName": "PLAYBOY.Disney"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0608128774803",
								"productName": "尖頭鞋-知性編織感尖頭低跟包鞋 K18-1.2",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/mmE5iUzaT8qGFZZ8fNTBjw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0608128774803-item-6712xf3x0450x0450-m.jpg",
								"saleRank7": 12,
								"price": 399,
								"store": {
									"storeId": "amaystyle",
									"storeName": "艾美時尚(A-May Style)"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0325111041689",
								"productName": "PAPORA托鞋．超人氣雙板帶貼亮珠楔型涼托鞋【K613-1】黑/藍/黃三色",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ITlSJbl7FFIQNXYM.TFneg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0325111041689-item-6111xf3x1000x1000-m.jpg",
								"saleRank7": 12,
								"price": 388,
								"store": {
									"storeId": "papora",
									"storeName": "PAPORA"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0556128166357",
								"productName": "[任選2件折50] 春夏線條感兩穿帶金環涼鞋/拖鞋(36-39)-2色 蘋果星沙",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/6Lz4S.stoULDZg2dh_NJaw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0556128166357-item-4418xf3x0600x0600-m.jpg",
								"saleRank7": 12,
								"price": 530,
								"store": {
									"storeId": "applestarry",
									"storeName": "蘋果星沙"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0685111456973",
								"productName": "涼拖鞋【6130】潮流多彩亮色系字母防水防滑海灘拖海灘鞋涼鞋拖鞋",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/2iLYknea7.aFzPo1zp_iyQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0685111456973-item-8774xf3x0400x0400-m.jpg",
								"saleRank7": 12,
								"price": 115,
								"store": {
									"storeId": "konen2",
									"storeName": "柯能時尚二店"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0984125906531",
								"productName": "韓妞中性彈性厚底涼鞋-D-Rainbow【A6588-119】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/o_nNe06_Igc_ePZHaCqelw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0984125906531-item-7587xf3x0500x0500-m.jpg",
								"saleRank7": 12,
								"price": 311,
								"store": {
									"storeId": "bigi0107888",
									"storeName": "Rainbow Shop"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0325117511781",
								"productName": "休閒鞋‧素面繫帶好穿真皮小白鞋休閒鞋【K0516】白色/黑色",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/MSZpvSp9ry8vP0RkNEcieg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0325117511781-item-5034xf3x0600x0600-m.jpg",
								"saleRank7": 12,
								"price": 448,
								"store": {
									"storeId": "papora",
									"storeName": "PAPORA"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0309121869287",
								"productName": "牛津鞋 雕花滾邊綁帶低跟鞋- 山打努SANDARU【101B957#46】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/8XugBuCTdJhHxn8eHmtasw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0309121869287-item-2992xf3x0600x0600-m.jpg",
								"saleRank7": 12,
								"price": 299,
								"store": {
									"storeId": "sandaru",
									"storeName": "山打努 SANDARU"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0325119934316",
								"productName": "平底鞋‧經典不敗款流蘇設計豆豆鞋【K1619】黑/灰/紅/杏/淺綠　",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/SyoFWHhC.A8xWz8Lk8i7Zw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0325119934316-item-2405xf3x0600x0600-m.jpg",
								"saleRank7": 12,
								"price": 199,
								"store": {
									"storeId": "papora",
									"storeName": "PAPORA"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084129674175",
								"productName": "MIUSTAR 清涼夏日金條人字踝帶軟底涼鞋(共2色，36-40)【NE1539ZP】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ZIIh5OcX.kw5gp1nHvWoHA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084129674175-item-0235xf3x1000x1000-m.jpg",
								"saleRank7": 11,
								"price": 499,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0325129461010",
								"productName": "平底鞋．韓潮方扣二穿式平底休閒鞋拖鞋【KY235】黑/白",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/loRLTlnRrJtSCC.lm_S.Lw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0325129461010-item-0400xf3x0600x0600-m.jpg",
								"saleRank7": 11,
								"price": 199,
								"store": {
									"storeId": "papora",
									"storeName": "PAPORA"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0510126275856",
								"productName": "涼鞋．個性貓頭鷹個性厚底涼鞋拖鞋．白鳥麗子",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/f5YtQkqEoWIvbZkmbxQTNw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0510126275856-item-9442xf3x0500x0500-m.jpg",
								"saleRank7": 11,
								"price": 289,
								"store": {
									"storeId": "baibeauty",
									"storeName": "白鳥麗子"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084130338259",
								"productName": "MIUSTAR 韓國配色麂皮網布透氣輕量布鞋(共2色，36-40)【NE1683ZP】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/W4RM2lL2UicVXbyJPJyCzg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084130338259-item-6470xf3x1000x1000-m.jpg",
								"saleRank7": 11,
								"price": 450,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0177123982818",
								"productName": "休閒鞋 韓系質感懶人休閒鞋 P-96",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/zHvMkn9i8eHVa6th.Cde8w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0177123982818-item-6313xf3x0600x0600-m.jpg",
								"saleRank7": 11,
								"price": 399,
								"store": {
									"storeId": "pklshop",
									"storeName": "尚美優品"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0325119636501",
								"productName": "休閒鞋‧繫帶經典不敗款休閒帆布鞋【KG8169】白/灰/黑/深藍　",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/jHo55oD9MUqyOfZOtw9m0g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0325119636501-item-0739xf3x0600x0600-m.jpg",
								"saleRank7": 11,
								"price": 299,
								"store": {
									"storeId": "papora",
									"storeName": "PAPORA"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0415107899857",
								"productName": "韓版春夏季小白鞋女厚底板鞋運動鞋休閒鞋學生女鞋跑步鞋透氣鞋子",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/pUhyArGFGk1eaYJ_gZbaNQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0415107899857-item-7711xf3x0800x0800-m.jpg",
								"saleRank7": 11,
								"price": 250,
								"store": {
									"storeId": "pipi",
									"storeName": "日韓流行館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0510114277141",
								"productName": "休閒鞋．甜美蝴蝶結流蘇平底包鞋．白鳥麗子",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/o9jR.dMXXG0R5DSGshinqQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0510114277141-item-1670xf3x0500x0500-m.jpg",
								"saleRank7": 11,
								"price": 289,
								"store": {
									"storeId": "baibeauty",
									"storeName": "白鳥麗子"
								}
							}
						}]
					}, {
						"categoryName": "流行女包熱銷榜",
						"storeRanks": [{
							"storeId": "sky_blue",
							"storeName": "天藍小舖"
						}, {
							"storeId": "shape",
							"storeName": "包飾衣院"
						}, {
							"storeId": "hanna",
							"storeName": "花花創意會社"
						}, {
							"storeId": "life_888",
							"storeName": "MY COLOR"
						}, {
							"storeId": "pgmall",
							"storeName": "PG美人網"
						}, {
							"storeId": "his_aime",
							"storeName": "東京企劃"
						}, {
							"storeId": "m7813141",
							"storeName": "寶來小鋪"
						}, {
							"storeId": "bigi0107888",
							"storeName": "Rainbow Shop"
						}, {
							"storeId": "anshop2015",
							"storeName": "AN SHOP"
						}, {
							"storeId": "life365",
							"storeName": "Life365"
						}, {
							"storeId": "j2",
							"storeName": "J II"
						}, {
							"storeId": "ttksm",
							"storeName": "踢踢韓物商城"
						}, {
							"storeId": "mila_story",
							"storeName": "米菈生活館"
						}, {
							"storeId": "konen2",
							"storeName": "柯能時尚二店"
						}, {
							"storeId": "funbaobao",
							"storeName": "雨朵小舖防水包包專賣店"
						}, {
							"storeId": "kiro_home",
							"storeName": "Kirohome"
						}, {
							"storeId": "daiso",
							"storeName": "DAISO大創線上購物"
						}, {
							"storeId": "pufii",
							"storeName": "PUFII"
						}, {
							"storeId": "funbox",
							"storeName": "funbox麗嬰國際玩具"
						}, {
							"storeId": "charmingbag",
							"storeName": "charming bag"
						}, {
							"storeId": "newtokyoqueen",
							"storeName": "東京靚包"
						}, {
							"storeId": "1974",
							"storeName": "BOBI"
						}, {
							"storeId": "bearbowl",
							"storeName": "熊大碗福利社"
						}, {
							"storeId": "angelnana",
							"storeName": "AngelNaNa"
						}, {
							"storeId": "japod",
							"storeName": "Japod國際購物網"
						}, {
							"storeId": "fufu",
							"storeName": "FuFu"
						}],
						"productRanks": [{
							"rankStatus": null,
							"product": {
								"productId": "p0195115766384",
								"productName": "手機袋-簡約單釦皮革手拿包/手機包-共4色-A17171533-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/IdakHPJVymXtAf8NF28M3Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195115766384-item-3854xf3x0600x0600-m.jpg",
								"saleRank7": 147,
								"price": 199,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195115316854",
								"productName": "斜背包-金屬插釦多夾層手拿/斜背包-共4色-A17171528-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/svqX9Nr8oXX5n0sPCbwp5Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195115316854-item-5143xf3x0600x0600-m.jpg",
								"saleRank7": 71,
								"price": 299,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195123992942",
								"productName": "包中包-緞布毛球手提/側背包-共3色-A03031021-天藍小舖　",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/L7TcD2fxRWtYQyE_ELel2A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195123992942-item-8974xf3x0600x0600-m.jpg",
								"saleRank7": 69,
								"price": 295,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195120782972",
								"productName": "包中包-精緻圓環提把流蘇斜背包-共4色-A17171613-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/fCQuFiTscMsi.rkq0Vvjyw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195120782972-item-8054xf3x0600x0600-m.jpg",
								"saleRank7": 67,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0195117257064",
								"productName": "手提包-簡約實用防潑水尼龍側背/水餃包-共5色-A03030945-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/yhDVg5yn9gtp8UVHWKo8Lg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195117257064-item-3395xf3x0600x0600-m.jpg",
								"saleRank7": 51,
								"price": 199,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195125578479",
								"productName": "包中包-氣質流蘇插針轉釦手提包-共4色-A03031043-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ivA1IQd5.gNDY8I9NQWxyg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195125578479-item-1734xf3x0600x0600-m.jpg",
								"saleRank7": 48,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195110213064",
								"productName": "後背包-簡約休閒雙拉鍊尼龍後背包-共2色-A12121049-天藍小舖　",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/hxtjTDQOLp5VkSH1u0sy9A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195110213064-item-6557xf3x0600x0600-m.jpg",
								"saleRank7": 43,
								"price": 299,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195122672434",
								"productName": "斜背包-skyblue自訂翻蓋壓紋皮革流蘇包-共4色-A17171655-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Lf1l5YmNptGPkc9tsgUwjw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195122672434-item-8078xf3x0600x0600-m.jpg",
								"saleRank7": 42,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195123087187",
								"productName": "包中包-韓版率性金屬斜背/手提/肩背包-共4色-A15152033-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/QSkJr5lsWkEeUwP6U.cemg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195123087187-item-6249xf3x0600x0600-m.jpg",
								"saleRank7": 37,
								"price": 368,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195118526748",
								"productName": "斜背包-韓版skyblue自訂簡約質感雙夾層斜背包-共4色-A17171578-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/5vl5SYJMPgvKLa5RUcQO8g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195118526748-item-6905xf3x0600x0600-m.jpg",
								"saleRank7": 36,
								"price": 295,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195127928592",
								"productName": "皮夾-質感燙印字母流蘇短夾-共5色-(特價品)-A08080633-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/YrC5rUIRrfAIvR_fhJKNDg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195127928592-item-0762xf3x0600x0600-m.jpg",
								"saleRank7": 33,
								"price": 149,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195126073263",
								"productName": "斜背包-皮帶扭結小方包-共4色-A17171726-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ZZxjUlI2KVG8hIn6Y0DJAg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195126073263-item-9182xf3x0600x0600-m.jpg",
								"saleRank7": 32,
								"price": 149,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195127372408",
								"productName": "後背包-skyblue自訂荔枝皮革後背包-共4色-A12121213-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/uEbrrDlni0Srm0FBWJ144g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195127372408-item-8632xf3x0600x0600-m.jpg",
								"saleRank7": 31,
								"price": 295,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0195119577463",
								"productName": "子母包-skyblue自訂好感女孩手提/斜背包-共6色-A15151989-天藍小舖　",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/6XZiUBZKjh4qS8O9cWUqwA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195119577463-item-8720xf3x0600x0600-m.jpg",
								"saleRank7": 31,
								"price": 295,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195125575595",
								"productName": "包中包-流蘇荔枝皮革包4件組-共4色-A15152043-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/hVwgdLkCrcIMQf5JJx.cQg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195125575595-item-3760xf3x0600x0600-m.jpg",
								"saleRank7": 30,
								"price": 199,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0195117797538",
								"productName": "斜背包-特色口袋皮革包中包/斜背包-共4色-A17171573-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/CpHuatoFtQLYacpxpGQsEA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195117797538-item-7264xf3x0600x0600-m.jpg",
								"saleRank7": 29,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195129579998",
								"productName": "化妝包-雙層尼龍化妝/收納包-共2色-(特價品)-A01010177-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/YHnKAasz09dqke.60ewvfA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195129579998-item-4516xf3x0600x0600-m.jpg",
								"saleRank7": 29,
								"price": 100,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0195126073390",
								"productName": "後背包-藤編皮質後背包-單1款-A12121205-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/BI6zj8wJ62yuMlc5ZBrsjw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195126073390-item-2438xf3x0600x0600-m.jpg",
								"saleRank7": 28,
								"price": 199,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p019571021124",
								"productName": "斜背包-細壓紋愛心鉚釘貝殼包-共5色-A17170787-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/SzbguUSGaL0L7V9GPr1HMQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p019571021124-item-1159xf3x0400x0400-m.jpg",
								"saleRank7": 28,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195101595447",
								"productName": "後背包-多拉鍊水洗皮後背包-單1款-A12120913-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/qiKY8iqX0kRY..FLlZUkrA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195101595447-item-3215xf3x0600x0600-m.jpg",
								"saleRank7": 27,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0362126761404",
								"productName": "預購-便攜式可折疊防水尼龍輕便雙肩後背包",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Ot6NUYwJ7bXSs99.IdQBWg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0362126761404-item-5460xf3x0735x0722-m.jpg",
								"saleRank7": 27,
								"price": 99,
								"store": {
									"storeId": "babybaby0107",
									"storeName": "芮絲2號店"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0195125172028",
								"productName": "化妝包-清新插畫風化妝收納包-共4色-(特價品)-A01010171-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/.VUQInDdRKUYqB97d2KLmw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195125172028-item-2197xf3x0600x0600-m.jpg",
								"saleRank7": 27,
								"price": 100,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195116152629",
								"productName": "肩背包-韓版柔軟雙繩肩背包中包-共4色-A15151957-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/O2dXbBwmKmRuxe.3ayrhiw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195116152629-item-5992xf3x0600x0600-m.jpg",
								"saleRank7": 26,
								"price": 490,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195121318736",
								"productName": "手提包-三夾層流蘇方形斜背包-共4色-A03030989-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/9sxd5fHMRVYsXi5q4CB8ww--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195121318736-item-2029xf3x0600x0600-m.jpg",
								"saleRank7": 26,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0452101084896",
								"productName": "水餃包 女用包 手提包 酒紅小水餃包",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/tyYKDRJZ8OsZqeiYuJyqGg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0452101084896-item-9973xf3x0922x1280-m.jpg",
								"saleRank7": 26,
								"price": 136,
								"store": {
									"storeId": "ttksm",
									"storeName": "踢踢韓物商城"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0295128423674",
								"productName": "包飾衣院-韓版多功能多隔層手機包 卡片包 零錢包 斜背包 兩用包 P1921 現貨+預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/gSAuS.RhaizvVbZF4DT3Fw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0295128423674-item-6401xf3x0500x0500-m.jpg",
								"saleRank7": 25,
								"price": 199,
								"store": {
									"storeId": "shape",
									"storeName": "包飾衣院"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p019596038494",
								"productName": "皮夾-多功能旅行錢包/護照夾/證件夾-共6色-(特價品)-A08080444-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ggPT9m_InDD7Kt8zpj7XJQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p019596038494-item-7463xf3x0600x0600-m.jpg",
								"saleRank7": 25,
								"price": 149,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195124373686",
								"productName": "包中包-skyblue自訂優雅手提/側背包-共4色-A03031028-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/L.kyOd7tel_hspPKqqABmA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195124373686-item-1891xf3x0600x0600-m.jpg",
								"saleRank7": 23,
								"price": 295,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195127326099",
								"productName": "包中包-韓版流蘇荔枝皮革肩背包-共4色-A15152049-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/P695CvgA6ZnN7Vs33vKKZw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195127326099-item-4587xf3x0600x0600-m.jpg",
								"saleRank7": 23,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195122282019",
								"productName": "後背包-skyblue自訂絨毛球翻蓋梯形包-共4色-A12121179-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Tldg4hA2_lfc_0K72GyejA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195122282019-item-2626xf3x0600x0600-m.jpg",
								"saleRank7": 23,
								"price": 295,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p1010106046954",
								"productName": "俏咪包  三用輕便尼龍斜背包 [LG-694]",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/h7oVpLby6H6OW5SpDUfQPw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p1010106046954-item-0316xf3x0500x0500-m.jpg",
								"saleRank7": 23,
								"price": 441,
								"store": {
									"storeId": "charmingbag",
									"storeName": "charming bag"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195124374033",
								"productName": "手提包-經典簡約大方肩背/側背包-共4色-A03031031-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ShMu5rHtbRQ7cy52d.D_jg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195124374033-item-0694xf3x0600x0600-m.jpg",
								"saleRank7": 22,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195128411114",
								"productName": "包中包-簡約單提把絲巾掛飾斜背包-共4色-A17171767-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Pdy0aMt6miGFI_msyBpgVQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195128411114-item-9259xf3x0600x0600-m.jpg",
								"saleRank7": 22,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195121319145",
								"productName": "包中包-極簡素面手提/斜背子母包-共5色-A03030990-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/eGfsGN8O6up8JNQwoi4DWw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195121319145-item-8370xf3x0600x0600-m.jpg",
								"saleRank7": 22,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0195129579264",
								"productName": "手提包-知性金屬大圓環流蘇側背包-共4色-A17171797-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/NzT_fpXqak8YHj5Hp0_8Qg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195129579264-item-9844xf3x0600x0600-m.jpg",
								"saleRank7": 22,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195108743674",
								"productName": "手提包-英文拼貼帆布斜背包-共3色-A03030900-天藍小舖　",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/_g2OAYZhV6ZhWSOml_Tz8g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195108743674-item-9903xf3x0600x0600-m.jpg",
								"saleRank7": 22,
								"price": 199,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0195105646251",
								"productName": "肩背包-多款可愛圖案帆布肩背包-共20色-(特價品)-A15151857-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/GQ7sXl29BjLCCe3bai4qbQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195105646251-item-8712xf3x0600x0600-m.jpg",
								"saleRank7": 21,
								"price": 199,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0195121817741",
								"productName": "斜背包-氣質金釦絨毛球手提包-共4色-A17171637-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Q4MoQMz9vlxFoPKeMGeElw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195121817741-item-2140xf3x0600x0600-m.jpg",
								"saleRank7": 21,
								"price": 299,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195122672118",
								"productName": "手提包-韓版skyblue自訂波士頓斜背包-共5色-A03031004-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/BZKIx.l2Uswx90jrnr5NGw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195122672118-item-8052xf3x0600x0600-m.jpg",
								"saleRank7": 21,
								"price": 295,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195123608968",
								"productName": "手拿包-skyblue自訂雙拉鍊多層斜背包-共4色-A17171678-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/0X3fUAV98nICPz4mhB21DQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195123608968-item-6815xf3x0600x0600-m.jpg",
								"saleRank7": 20,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195104327721",
								"productName": "手機袋-素面磨紗皮拉鍊手機包-共6色-(特價品)-A09090045-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/fi3Nl5oTmR5LamB9vijNbA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195104327721-item-1790xf3x0600x0600-m.jpg",
								"saleRank7": 20,
								"price": 149,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0110129345775",
								"productName": "Kipling 手提側背後背包",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/AqMe60nU.XVJA9qDCpcDeg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0110129345775-item-0973xf3x0650x0648-m.jpg",
								"saleRank7": 20,
								"price": 1770,
								"store": {
									"storeId": "kipling",
									"storeName": "Kipling官方旗艦店"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195126731224",
								"productName": "手提包-俏皮圖案黑底帆布肩背包-共20色-(特價品)-A15152047-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/WU9l08__ozz3eNeS1_c0QA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195126731224-item-5232xf3x0600x0600-m.jpg",
								"saleRank7": 19,
								"price": 199,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0195126076683",
								"productName": "包中包-甜美流蘇束口水桶包-共4色-A17171729-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/CKPTVlAyfGPZdwzRiX485A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195126076683-item-7229xf3x0600x0600-m.jpg",
								"saleRank7": 19,
								"price": 490,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0195112790794",
								"productName": "收納袋-黑白圖紋防刮紋鑰匙圈化妝包-共6色-(特價品)-A09090068-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/SZKlIHRns8e1uSEfXd8XjA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195112790794-item-4966xf3x0600x0600-m.jpg",
								"saleRank7": 19,
								"price": 100,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195129579965",
								"productName": "皮夾-簡約素面荔枝皮革長夾-共5色-(特價品)-A08080642-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/kViEFnuW6d4S0MPz.NsLcg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195129579965-item-7946xf3x0600x0600-m.jpg",
								"saleRank7": 19,
								"price": 149,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p019596033044",
								"productName": "皮夾-精緻鐵牌十字紋長夾-共3色-(特價品)-A08080443-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/BNBuSsgqNn1Ri7A__b_3Sw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p019596033044-item-5898xf3x0600x0600-m.jpg",
								"saleRank7": 19,
								"price": 199,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195125172390",
								"productName": "肩背包-skyblue自訂知性皮帶釦側背包-共4色-A03031039-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/W4c73Sxa0JK7GysqZkU9dQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195125172390-item-3305xf3x0600x0600-m.jpg",
								"saleRank7": 18,
								"price": 295,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0195124497485",
								"productName": "手提包-復古圓珠流蘇側背包-共4色-A03031029-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/H3XBB2yvCWC0Exb1UBygHg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195124497485-item-1994xf3x0600x0600-m.jpg",
								"saleRank7": 18,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p045292053219",
								"productName": "水餃包 韓國進口 女用包 手提包 小水餃包",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/oVTChKJ5i036Aiem8C_VYQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p045292053219-item-7588xf3x0500x0500-m.jpg",
								"saleRank7": 18,
								"price": 146,
								"store": {
									"storeId": "ttksm",
									"storeName": "踢踢韓物商城"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195121818152",
								"productName": "斜背包-skyblue自訂翻蓋多夾層手拿包-共5色-A17171639-天藍小舖　",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/SMm7qtEub9E1Yc3EXQhyCw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195121818152-item-2243xf3x0600x0600-m.jpg",
								"saleRank7": 18,
								"price": 295,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195124718412",
								"productName": "肩背包-韓系大容量托特包中包-共4色-A15152040-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/d3EEFW4vSjpEjOZvkpwKaQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195124718412-item-7613xf3x0600x0600-m.jpg",
								"saleRank7": 17,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195128409911",
								"productName": "側背包-3WAY翻蓋配色皮帶釦後背包-共4色-A12121229-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/NABLlNI0QIsw3inpyPrQng--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195128409911-item-3854xf3x0600x0600-m.jpg",
								"saleRank7": 17,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0195129578887",
								"productName": "包中包-配色皮帶圓環束口側背包-共4色-A17171793-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/d1It3lG5vNE3M9i9kJ3glQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195129578887-item-4387xf3x0600x0600-m.jpg",
								"saleRank7": 17,
								"price": 195,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p015346808543",
								"productName": "寶來小舖*小貓耳朵腳丫後背包/共5色 $270",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/qgDF3489CC.PYGXWu_oyGA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p015346808543-item-2570xf3x0300x0300-m.jpg",
								"saleRank7": 17,
								"price": 176,
								"store": {
									"storeId": "m7813141",
									"storeName": "寶來小鋪"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0195109262960",
								"productName": "後背包-簡約時髦鉚釘尼龍後背包-單一款-A12121031-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/dKtG4kI7xOTMhsK2dySReQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195109262960-item-1755xf3x0600x0600-m.jpg",
								"saleRank7": 17,
								"price": 299,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0829103459320",
								"productName": "S’aime東京企劃【BG6045-S】HOLLY荷莉~半月吊飾馬鞍小包(S) 包包 皮包",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/LjAFO2mEt1yjh0JxJTNydA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0829103459320-item-5932xf3x0400x0400-m.jpg",
								"saleRank7": 16,
								"price": 1380,
								"store": {
									"storeId": "his_aime",
									"storeName": "東京企劃"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0195119124782",
								"productName": "斜背包-韓版skyblue自訂極簡斜背包-共4色-A17171584-天藍小舖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/dmUURUX.ziuR.yHt5E2rCA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0195119124782-item-3901xf3x0600x0600-m.jpg",
								"saleRank7": 16,
								"price": 290,
								"store": {
									"storeId": "sky_blue",
									"storeName": "天藍小舖"
								}
							}
						}]
					}, {
						"categoryName": "時尚美妝熱銷榜",
						"storeRanks": [{
							"storeId": "s3",
							"storeName": "小三美日"
						}, {
							"storeId": "watsons",
							"storeName": "屈臣氏Watsons"
						}, {
							"storeId": "86shops",
							"storeName": "86小舖"
						}, {
							"storeId": "cosmed",
							"storeName": "康是美藥妝店"
						}, {
							"storeId": "fdp",
							"storeName": "巴黎草莓"
						}, {
							"storeId": "lrp",
							"storeName": "理膚寶水官方旗艦店"
						}, {
							"storeId": "bg_shop",
							"storeName": "BG Shop"
						}, {
							"storeId": "daiso",
							"storeName": "DAISO大創線上購物"
						}, {
							"storeId": "hairsalon",
							"storeName": "幸福泉平價美妝"
						}, {
							"storeId": "paristing",
							"storeName": "巴黎丁"
						}, {
							"storeId": "cherryshop1988",
							"storeName": "櫻桃飾品"
						}, {
							"storeId": "cookie588",
							"storeName": "庫奇小舖"
						}, {
							"storeId": "t-singmarket",
							"storeName": "T-sing Market"
						}, {
							"storeId": "ezmore",
							"storeName": "ezmore購物網"
						}, {
							"storeId": "muji",
							"storeName": "MUJI無印良品"
						}, {
							"storeId": "nailsmall",
							"storeName": "Nails Mall指甲美妝材料商城"
						}, {
							"storeId": "naruko",
							"storeName": "NARUKO牛爾"
						}, {
							"storeId": "babu",
							"storeName": "巴布百貨"
						}, {
							"storeId": "docomo",
							"storeName": "森田藥粧量販店"
						}, {
							"storeId": "loreal-paris",
							"storeName": "LOREAL PARIS巴黎萊雅旗艦店"
						}, {
							"storeId": "maybelline-tw",
							"storeName": "媚比琳MAYBELLINE官方旗艦店"
						}, {
							"storeId": "hygeia",
							"storeName": "e-nail 水指甲"
						}, {
							"storeId": "ur8d",
							"storeName": "UR8D 時尚購物網"
						}, {
							"storeId": "gily",
							"storeName": "聚美小舖"
						}, {
							"storeId": "vichy",
							"storeName": "薇姿VICHY官方旗艦館"
						}, {
							"storeId": "ap",
							"storeName": "淨妍美肌"
						}],
						"productRanks": [{
							"rankStatus": "up",
							"product": {
								"productId": "p03304048014",
								"productName": "測試商品【572490】蜜妮含水防曬保濕水凝乳50g",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/.GEqQob5LXZceeeGBO6_FA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p03304048014-item-6268xf3x0600x0600-m.jpg",
								"saleRank7": 475,
								"price": 174,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0319115200186",
								"productName": "【理膚寶水】瞬效收斂控油噴霧150ml",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/6qzinOhhgBvCzqUmHUHFWw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0319115200186-item-8473xf3x0600x0600-m.jpg",
								"saleRank7": 386,
								"price": 490,
								"store": {
									"storeId": "lrp",
									"storeName": "理膚寶水官方旗艦店"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0892110999020",
								"productName": "Miki Queen 超防水抗暈眼線膠筆 (Hello Kitty限定版) 1.3g【BG Shop】~ 3色供選 ~",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/3BI0PCyspAslkDjSbOFcGw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0892110999020-item-9687xf3x0500x0500-m.jpg",
								"saleRank7": 316,
								"price": 169,
								"store": {
									"storeId": "bg_shop",
									"storeName": "BG Shop"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0330101184162",
								"productName": "Biore含水防曬清透水凝露 PA++++ 90ml【屈臣氏】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xI.Z8QC1PPHiDtHOz8Xi_Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0330101184162-item-8441xf3x0600x0600-m.jpg",
								"saleRank7": 280,
								"price": 184,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p033029722678",
								"productName": "DR.WU 玻尿酸保濕化妝水 150ML【屈臣氏】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/.TiyUyFc2sWocv7EI_rFPw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033029722678-item-1660xf3x0650x0650-m.jpg",
								"saleRank7": 272,
								"price": 350,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p033014585750",
								"productName": "【屈臣氏】蜜妮 深層卸粧精華露_230ml",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/zyfVwM3kWZp6GuvyWp74Hw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033014585750-item-0156xf3x0600x0600-m.jpg",
								"saleRank7": 260,
								"price": 130,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p048633722135",
								"productName": "花王蒸氣感溫熱眼罩(14枚入)玫瑰/薰衣草/洋甘菊/森林/柚香【小三美日】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/51M9S4.Yg0QXpj1CLEyKvQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048633722135-item-5287xf3x0600x0600-m.jpg",
								"saleRank7": 254,
								"price": 299,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p033043663993",
								"productName": "SOFINA芯美顏日間保濕防護乳 清爽型  SPF50",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/a0iswP3zTYWK3nFlgY7IlA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033043663993-item-5883xf3x0387x0470-m.jpg",
								"saleRank7": 246,
								"price": 600,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p048660387817",
								"productName": "acid hair 酸蛋白保濕洗髮精/滋養霜 (800ml)【小三美日】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/a1E1A_e7DJCsulmZYjM5Hw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048660387817-item-8819xf3x0600x0600-m.jpg",
								"saleRank7": 238,
								"price": 333,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p048684675098",
								"productName": "直覺 Instinct 精油洗髮精(2000ml) 多款可選【小三美日】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xccy2jjwoo11T4ovPhI30A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048684675098-item-4446xf3x0600x0600-m.jpg",
								"saleRank7": 231,
								"price": 199,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p037292000068",
								"productName": "UK羊胎素玻尿酸 面霜 _ An Style (新品上市)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/2iu4DCR1cq6vdxpc2VNkaA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p037292000068-item-4637xf3x0600x0600-m.jpg",
								"saleRank7": 201,
								"price": 1900,
								"store": {
									"storeId": "ladeartw",
									"storeName": "UK x LADEAR官方旗艦館"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0662109719641",
								"productName": "INNER SKIN 毛孔緊緻調理精華 50ml ◆86小舖◆",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/hl8Y5vh1PRE3_8ryq3EpDg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0662109719641-item-2656xf3x0700x0700-m.jpg",
								"saleRank7": 192,
								"price": 349,
								"store": {
									"storeId": "86shops",
									"storeName": "86小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p03304051403",
								"productName": "測試商品【142537】蜜妮深層卸粧乳180ML",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/G7r1b6HKd9Wk.SK5QJ4wFQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p03304051403-item-5091xf3x0650x0650-m.jpg",
								"saleRank7": 191,
								"price": 131,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p033015924468",
								"productName": "【屈臣氏】ST.CLARE 粉刺速淨MP3組合",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/_G0qw4xxsRrN3BIv1YJ7tw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033015924468-item-3141xf3x0650x0650-m.jpg",
								"saleRank7": 166,
								"price": 250,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0662119824595",
								"productName": "Miss Hana 花娜小姐 X CHOO CHOO CAT 滾珠香水筆10ml 花漾甜蜜/清新小蒼蘭 ◆86小舖◆",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ewKM87acCdGLiBEh8d8BkA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0662119824595-item-0289xf3x0700x0700-m.jpg",
								"saleRank7": 139,
								"price": 199,
								"store": {
									"storeId": "86shops",
									"storeName": "86小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p033032191828",
								"productName": "蘇菲娜 Primavista Ange漾緁 控油瓷效妝前隔離乳【屈臣氏】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/doBJk5GLgCjDRQodqcO1xg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033032191828-item-4266xf3x0600x0600-m.jpg",
								"saleRank7": 138,
								"price": 350,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p03304614678",
								"productName": "FINO高效滲透護髮膜(沖洗型)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/or_.lr0YsWpscNhc4vgxVg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p03304614678-item-9575xf3x0600x0600-m.jpg",
								"saleRank7": 136,
								"price": 189,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0319129451247",
								"productName": "理膚寶水 毛孔緊緻控油保濕乳40ml 熱銷超值組",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/soC7fqO.jE7BEU6ZJW8CGQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0319129451247-item-3647xf3x0600x0600-m.jpg",
								"saleRank7": 132,
								"price": 750,
								"store": {
									"storeId": "lrp",
									"storeName": "理膚寶水官方旗艦店"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0285112267272",
								"productName": "Jo Malone 英國經典香水 試管小香 1.5ml 全新原廠裸管 多種香味可選 - WBK SHOP",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/aS16JrZaHv48Mfq1jGNbvw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0285112267272-item-5119xf3x0600x0600-m.jpg",
								"saleRank7": 122,
								"price": 131,
								"store": {
									"storeId": "wbkshop",
									"storeName": "WBK SHOP"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0740129143902",
								"productName": "【保證最低價】白金級QB零體味24小時持久體香棒20g+體香膏隨身包*3入 抗異味、抗菌耐汗 腋下足部",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/iuqORbJ8j0QZXHSCv08hxg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0740129143902-item-2325xf3x1000x1000-m.jpg",
								"saleRank7": 116,
								"price": 263,
								"store": {
									"storeId": "qandp",
									"storeName": "日本皇后與公主"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0319120510855",
								"productName": "抗痘調理 冬季獨家組",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/kyzfke9QJb0VUUW9t_LQHg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0319120510855-item-1502xf3x0600x0600-m.jpg",
								"saleRank7": 111,
								"price": 950,
								"store": {
									"storeId": "lrp",
									"storeName": "理膚寶水官方旗艦店"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p006143047458",
								"productName": "花王香皂 優雅花香禮盒85g*12入",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/QarFBnYZbN4AshOzQ25ITg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p006143047458-item-3728xf3x0500x0500-m.jpg",
								"saleRank7": 110,
								"price": 105,
								"store": {
									"storeId": "kao-taiwan",
									"storeName": "花王旗艦館"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0662125578214",
								"productName": "日本 KOSE 高絲 雪肌粹 保濕洗面乳(增量版) 120g 日本7-11限定 ◆86小舖◆",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/SVRDi9Vn3yQS1GFpkYHTww--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0662125578214-item-8923xf3x0700x0700-m.jpg",
								"saleRank7": 109,
								"price": 199,
								"store": {
									"storeId": "86shops",
									"storeName": "86小舖"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0073128370763",
								"productName": "LOREAL Paris 巴黎萊雅 花漾誘色水唇膏 (共10色) _3g",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/5vwwDPqaypLJbiLQbLvzTg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0073128370763-item-0293xf3x1000x1000-m.jpg",
								"saleRank7": 108,
								"price": 286,
								"store": {
									"storeId": "loreal-paris",
									"storeName": "LOREAL PARIS巴黎萊雅旗艦店"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p048692156683",
								"productName": "ROHTO肌研 極潤玻尿酸化妝水/ 極潤乳液/ 白潤美白化妝水/ 白潤乳液【小三美日】原價$299",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/OmOOeF.9v._P_q0ZrybSgw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048692156683-item-0689xf3x0600x0600-m.jpg",
								"saleRank7": 108,
								"price": 259,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0662124467784",
								"productName": "韓國 LANEIGE 蘭芝 超放電晶潤雙色唇膏 口紅 2g 多色可選/宋慧喬/李聖經代言 ◆86小舖◆",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/i0kdF0.4Soe7NzwOxK2yqg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0662124467784-item-5974xf3x0700x0700-m.jpg",
								"saleRank7": 106,
								"price": 650,
								"store": {
									"storeId": "86shops",
									"storeName": "86小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0319127637176",
								"productName": "理膚寶水 瞬效控油噴霧50ml",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ONH8ucw_tTY1oVzFjJn4Qw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0319127637176-item-8178xf3x0600x0600-m.jpg",
								"saleRank7": 103,
								"price": 179,
								"store": {
									"storeId": "lrp",
									"storeName": "理膚寶水官方旗艦店"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p033018980785",
								"productName": "【屈臣氏】曼秀雷敦 Acnes  藥用抗痘UV潤色隔離乳SPF50 30g",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/TqN6y3OuTbTMrCv6lbgsHw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033018980785-item-2534xf3x0600x0600-m.jpg",
								"saleRank7": 101,
								"price": 150,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p066238936558",
								"productName": "花王 蒸氣感 溫熱眼罩 14枚入/盒裝 ◆86小舖◆",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/o6_mF3tNLq727nmErqRr5A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p066238936558-item-8421xf3x0600x0600-m.jpg",
								"saleRank7": 101,
								"price": 299,
								"store": {
									"storeId": "86shops",
									"storeName": "86小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0470119328082",
								"productName": "【Miss Sugar】泰國皇家足貼 ROYAL足貼 10入 可使用5次",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/7NkuCQexQtN4V_CinFBJFQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0470119328082-item-5521xf3x0800x0800-m.jpg",
								"saleRank7": 100,
								"price": 142,
								"store": {
									"storeId": "miss.sugar",
									"storeName": "MISS.SUGAR"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p048641337090",
								"productName": "韓國Elastine 香水洗髮精/潤髮乳(600ml)【小三美日】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/kHEQm67qh2FHVCW8aYCX6A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048641337090-item-7077xf3x0600x0600-m.jpg",
								"saleRank7": 92,
								"price": 159,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p066280671949",
								"productName": "【買一送一】KAFEN 卡氛 極致修護摩洛哥油 100mL【86小舖】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/7gO3rfRfBQOD9bGihX1wAA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p066280671949-item-2652xf3x0600x0600-m.jpg",
								"saleRank7": 89,
								"price": 800,
								"store": {
									"storeId": "86shops",
									"storeName": "86小舖"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0740129143533",
								"productName": "【保證最低價】白金級QB零體味7天持久體香膏6g+體香膏隨身包*3入  制汗 抗異味 腋下 足",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/e3K07fqJOR_rvo0Yj9sbwg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0740129143533-item-9886xf3x1000x1000-m.jpg",
								"saleRank7": 87,
								"price": 191,
								"store": {
									"storeId": "qandp",
									"storeName": "日本皇后與公主"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0285121801459",
								"productName": "Jo Malone 英國經典香水 試管小香 1.5ml 全新原廠裸管 多種香味可選 - WBK SHOP",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/YGP7DcCUgjwhbfABAio0PA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0285121801459-item-9163xf3x0600x0600-m.jpg",
								"saleRank7": 83,
								"price": 131,
								"store": {
									"storeId": "wbkshop",
									"storeName": "WBK SHOP"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p033045094764",
								"productName": "1101透美顏日間保濕防護乳 SPF50【屈臣氏】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/9vApM7Co_7wMvxgLpJm6pg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033045094764-item-5443xf3x0600x0600-m.jpg",
								"saleRank7": 82,
								"price": 338,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0285112267004",
								"productName": "Jo Malone 英國經典香水 試管小香 1.5ml 黑莓/牡丹/黑石榴/青檸/含羞草 - WBK SHOP",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/d69fPZNFFRcE0jPxzygtdA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0285112267004-item-5788xf3x0600x0600-m.jpg",
								"saleRank7": 79,
								"price": 114,
								"store": {
									"storeId": "wbkshop",
									"storeName": "WBK SHOP"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0328124109622",
								"productName": "韓國 MOETA 絢色惡魔染髮焗油安瓶 30ml",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/IxxJIXXimdjH829zSC4.zw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0328124109622-item-2034xf3x0500x0500-m.jpg",
								"saleRank7": 73,
								"price": 127,
								"store": {
									"storeId": "t-singmarket",
									"storeName": "T-sing Market"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p066224664159",
								"productName": "最新 Vaseline凡士林 可可深層/蘆薈清爽/燕麥全效滋養 600ml  ◆86小舖◆",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/niMDT6ql08gDKp_mdF2LpQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p066224664159-item-7508xf3x0700x0700-m.jpg",
								"saleRank7": 71,
								"price": 145,
								"store": {
									"storeId": "86shops",
									"storeName": "86小舖"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0149124137951",
								"productName": "美國 Dermisa 淡斑嫩白皂 85g【美日多多】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ZPDoaOU8AzlKhUaY2VAj7A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0149124137951-item-0144xf3x1000x1000-m.jpg",
								"saleRank7": 71,
								"price": 129,
								"store": {
									"storeId": "yambb",
									"storeName": "美日多多"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0662126189879",
								"productName": "韓國 MISSHA 香水噴霧 120mL 三款可選/身體香氛噴霧 ◆86小舖◆",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/D_lBF4nKJXDn5_NPo._A.w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0662126189879-item-4575xf3x0700x0700-m.jpg",
								"saleRank7": 67,
								"price": 229,
								"store": {
									"storeId": "86shops",
									"storeName": "86小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p048679988983",
								"productName": "PARASOLA 娜麗絲 NARIS UP 小太陽保濕防曬噴霧(SPF50)50g【小三美日】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Xx.lZnIu1bP6cptbqcFqHg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048679988983-item-2182xf3x0600x0600-m.jpg",
								"saleRank7": 62,
								"price": 299,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0405125978958",
								"productName": "韓國 cocod or 室內擴香瓶 200ml【巴布百貨】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xZrNhCNSRJjUBeNTwSvgog--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0405125978958-item-2869xf3x0600x0600-m.jpg",
								"saleRank7": 60,
								"price": 170,
								"store": {
									"storeId": "babu",
									"storeName": "巴布百貨"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p048632952171",
								"productName": "NIVEA妮維雅 嫩白潤膚乳液400ml【小三美日】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/OLSbzQe_jj.0VHdJ2.RZBQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048632952171-item-4348xf3x0600x0600-m.jpg",
								"saleRank7": 56,
								"price": 219,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0681125337320",
								"productName": "韓國 MOETA 絢色惡魔顏色護髮焗油安瓶(30ml)【庫奇小舖】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Q1hWOSNuaBD0tekW8aGcMg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0681125337320-item-3252xf3x0750x0750-m.jpg",
								"saleRank7": 56,
								"price": 127,
								"store": {
									"storeId": "cookie588",
									"storeName": "庫奇小舖"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p033036523372",
								"productName": "SOFINA 蘇菲娜 透美顏美白日間保濕防護乳【屈臣氏】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/.w7AWfLP4v_mYMZenUacAw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033036523372-item-9348xf3x0600x0600-m.jpg",
								"saleRank7": 55,
								"price": 375,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p037281580991",
								"productName": "UK 羊胎素 玻尿酸 肌底液 _ An Style",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/SYmB8sGR85QzcgRCFQ7Vqw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p037281580991-item-7078xf3x0600x0600-m.jpg",
								"saleRank7": 54,
								"price": 900,
								"store": {
									"storeId": "ladeartw",
									"storeName": "UK x LADEAR官方旗艦館"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0486122093893",
								"productName": "DHC 純欖護唇膏期間限定版(1.5g) 兩款可選【小三美日】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/FIhw3P72zDQ__UxESSsJfA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0486122093893-item-6410xf3x0600x0600-m.jpg",
								"saleRank7": 53,
								"price": 199,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0662111651919",
								"productName": "FEAZAC 舒科 瞬效潤澤香水護髮油90ml 乾溼兩用/免沖洗  ◆86小舖◆",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/OD4Mar_xjMZ3.ZAKxf7kPQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0662111651919-item-8564xf3x0700x0700-m.jpg",
								"saleRank7": 50,
								"price": 499,
								"store": {
									"storeId": "86shops",
									"storeName": "86小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p048642505049",
								"productName": "韓國On The Body 香水有機沐浴露(900g)【小三美日】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/bwDwiguAYMBpwFryjQbelg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048642505049-item-3801xf3x0600x0600-m.jpg",
								"saleRank7": 49,
								"price": 169,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p010372230800",
								"productName": "杏輝 蕾蒂凱薾 私密潔淨 專科使用 200ml/瓶【i -優】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/L4TzixUTTyrEwceDxo.VzQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p010372230800-item-6753xf3x0700x0700-m.jpg",
								"saleRank7": 48,
								"price": 299,
								"store": {
									"storeId": "iu",
									"storeName": "i-優"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0740123011421",
								"productName": "韓國 APIEU 香氛滾珠香水瓶 10ml 小香水 滾珠 身體 香氛 滾珠香水 Jo malone A pieu APIEU",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/k2yrnpL.DJzVhMBCM1BBdg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0740123011421-item-0874xf3x0700x0700-m.jpg",
								"saleRank7": 48,
								"price": 135,
								"store": {
									"storeId": "kstyle",
									"storeName": "K Style 韓流小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0486121984907",
								"productName": "韓國 cocod or 室內擴香瓶(200ml) 5款可選【小三美日】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/F4Pwi.dyyI43CPSMCSorHQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0486121984907-item-0754xf3x0600x0600-m.jpg",
								"saleRank7": 48,
								"price": 199,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p066249241364",
								"productName": "【限定下殺】Elastine 奢華香水洗/潤髮乳◆86小舖◆",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/f9Cs40nQYNAWA1wNtO7liA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p066249241364-item-4768xf3x0700x0700-m.jpg",
								"saleRank7": 46,
								"price": 159,
								"store": {
									"storeId": "86shops",
									"storeName": "86小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p009848999244",
								"productName": "★微風美妝★ 港香蘭 何首烏亮澤洗髮精 500ml",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/LV.k4KMPldspcGIswJRonA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p009848999244-item-6741xf3x0400x0400-m.jpg",
								"saleRank7": 45,
								"price": 312,
								"store": {
									"storeId": "breezestore",
									"storeName": "微風藥妝"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0486108168539",
								"productName": "SHISEIDO 資生堂 夢思嬌眼線液(7ml)【小三美日】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/dhe9dWtqQld984JC7bGvJA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0486108168539-item-3788xf3x0450x0450-m.jpg",
								"saleRank7": 43,
								"price": 159,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p048645685879",
								"productName": "Pelican 沛麗康 背部專用潔膚石鹼潔膚皂(135g) for back【小三美日】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/.urYSK_wUaSaQ.dSM4FrFQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048645685879-item-6615xf3x0600x0600-m.jpg",
								"saleRank7": 43,
								"price": 159,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p033021704506",
								"productName": "【屈臣氏】海倫仙度絲 去屑洗髮乳(薄荷舒爽)1000ml+(絲滑)200ml",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/hCoAnIyStm1RqLoxlwhsew--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033021704506-item-3021xf3x0952x1149-m.jpg",
								"saleRank7": 40,
								"price": 269,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0486127730324",
								"productName": "韓國 shevely 乾洗髮清爽噴霧(200ml) 4款可選【小三美日】免沖洗/網友好評熱烈推薦",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/hAhxDYJTHehbTHqR7_OxYg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0486127730324-item-5822xf3x0500x0500-m.jpg",
								"saleRank7": 40,
								"price": 449,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p048632771745",
								"productName": "Vaseline 凡士林身體乳液 600ml【小三美日】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/N5LXToG.AwHeglwqyC3uEw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048632771745-item-7870xf3x0600x0600-m.jpg",
								"saleRank7": 39,
								"price": 145,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0486130585058",
								"productName": "【限購1件】韓國 MISSHA 身體香氛噴霧(120ml)橙花雪松/杏桃蜂蜜【小三美日】原價$229 售完止",
								"largeMainImageUrl": "",
								"saleRank7": 39,
								"price": 0,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}]
					}, {
						"categoryName": "型男歐巴熱銷榜",
						"storeRanks": [{
							"storeId": "a74226",
							"storeName": "小二‧布屋"
						}, {
							"storeId": "outerspace",
							"storeName": "OuterSpace"
						}, {
							"storeId": "amyeshop",
							"storeName": "艾咪e舖"
						}, {
							"storeId": "osfever",
							"storeName": "熱血"
						}, {
							"storeId": "levi",
							"storeName": "Levi's官方旗艦店"
						}, {
							"storeId": "jerry",
							"storeName": "JERRY衣學院"
						}, {
							"storeId": "free_shop",
							"storeName": "Free Shop"
						}, {
							"storeId": "manstyle2010",
							"storeName": "Manstyle潮流嚴選"
						}, {
							"storeId": "caco",
							"storeName": "CACO"
						}, {
							"storeId": "kuga",
							"storeName": "KUGA男角力"
						}, {
							"storeId": "bestshop",
							"storeName": "BESTshop"
						}, {
							"storeId": "player-one",
							"storeName": "player"
						}, {
							"storeId": "jsmix",
							"storeName": "BEMAX胖胖星球"
						}, {
							"storeId": "stage",
							"storeName": "STAGE"
						}, {
							"storeId": "rovoleta",
							"storeName": "ROVOLETA."
						}, {
							"storeId": "howkan",
							"storeName": "Howkan商城"
						}, {
							"storeId": "taiji19810829",
							"storeName": "TAIJI"
						}, {
							"storeId": "esoxshop",
							"storeName": "衣襪酷 EWAKU"
						}, {
							"storeId": "magicman",
							"storeName": "Magic Man"
						}, {
							"storeId": "obi-yuan",
							"storeName": "obi yuan 奧比原"
						}, {
							"storeId": "dickies_taiwan",
							"storeName": "Dickies Taiwan"
						}, {
							"storeId": "seventyage",
							"storeName": "柒零年代"
						}, {
							"storeId": "sunflower",
							"storeName": "三花棉業 sunflower"
						}, {
							"storeId": "bnbjeans",
							"storeName": "B&B Jeans"
						}, {
							"storeId": "trendy",
							"storeName": "潮段班"
						}, {
							"storeId": "deers",
							"storeName": "帝爾斯 Deers"
						}],
						"productRanks": [{
							"rankStatus": null,
							"product": {
								"productId": "p039172144411",
								"productName": "短T JerryShop【GGD0001】GILDAN 76000素面圓筒T 短TEE 素色 T恤 圓領",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/K5jXLxR1Xji7fnACRSQBRA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p039172144411-item-1305xf3x0400x0400-m.jpg",
								"saleRank7": 120,
								"price": 150,
								"store": {
									"storeId": "jerry",
									"storeName": "JERRY衣學院"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p091980130984",
								"productName": "GILDAN經銷商 美國棉 圓領 素面短T 內搭 素色T恤 76000型【GD0001】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/X_khAJULD5a1.khp_jTQZg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p091980130984-item-8022xf3x0500x0500-m.jpg",
								"saleRank7": 83,
								"price": 168,
								"store": {
									"storeId": "bestshop",
									"storeName": "BESTshop"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p024296639631",
								"productName": "綜藝玩很大Mr.Player【台版玩T】黃",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/M0ZeJ55TwSZyy.yP9olXOg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p024296639631-item-3780xf3x1400x0807-m.jpg",
								"saleRank7": 66,
								"price": 500,
								"store": {
									"storeId": "howkan",
									"storeName": "Howkan商城"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0553104750841",
								"productName": "Levis  Pride彩虹平權 Logo Tee",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/FHnIJd9ZSbZCQiRjnKwCbw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0553104750841-item-1957xf3x1000x1000-m.jpg",
								"saleRank7": 52,
								"price": 1040,
								"store": {
									"storeId": "levi",
									"storeName": "Levi's官方旗艦店"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0864130330620",
								"productName": "FW 閃電狼熱浪款T恤 黑色 短袖 純棉 台灣製",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ZhTRaw44U.7kf8N8WoRHIQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0864130330620-item-0064xf3x0600x0600-m.jpg",
								"saleRank7": 34,
								"price": 690,
								"store": {
									"storeId": "flashwolves",
									"storeName": "閃電狼職業電競隊"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p024296640130",
								"productName": "綜藝玩很大Mr.Player【台版玩T】黑",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/9IC2bRbbWUxYWyGoUakiqg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p024296640130-item-7349xf3x1400x0807-m.jpg",
								"saleRank7": 33,
								"price": 500,
								"store": {
									"storeId": "howkan",
									"storeName": "Howkan商城"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0753128259863",
								"productName": "OUTER SPACE JUST WEAR IT T恤(白 / 黑)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/URg4rN3vfManl9lx8Jg6gQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0753128259863-item-6599xf3x0700x0700-m.jpg",
								"saleRank7": 20,
								"price": 980,
								"store": {
									"storeId": "outerspace",
									"storeName": "OuterSpace"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0774129692065",
								"productName": "Free Shop 美國人氣T-shit品牌好評不斷認證經銷商 短T 素T 美國棉 T恤 素面圓領T 短袖上衣【QGD76000】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/YNDUjEaYY8B6.wc5q5TYDQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0774129692065-item-7637xf3x0440x0440-m.jpg",
								"saleRank7": 20,
								"price": 135,
								"store": {
									"storeId": "free_shop",
									"storeName": "Free Shop"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0753127596281",
								"productName": "OUTER SPACE JUST SUCK IT T恤(白 / 黑)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/owQ8WWmFNfUmkpvpMsJIOw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0753127596281-item-4085xf3x0700x0700-m.jpg",
								"saleRank7": 19,
								"price": 1080,
								"store": {
									"storeId": "outerspace",
									"storeName": "OuterSpace"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0096111002354",
								"productName": "男裝上衣海軍風船錨數字圓領短袖T恤大尺碼男【09B0692】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/qU7rbk7mPmNy9L.Hb0r0kg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0096111002354-item-0002xf3x0400x0400-m.jpg",
								"saleRank7": 18,
								"price": 144,
								"store": {
									"storeId": "manstyle2010",
									"storeName": "Manstyle潮流嚴選"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p091982042638",
								"productName": "GILDAN經銷商 美國棉 圓領 素面短T 內搭 素色T恤 76000型【GD0001】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/6DeRh_du7mF1VTlktc_yhQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p091982042638-item-6419xf3x0500x0500-m.jpg",
								"saleRank7": 18,
								"price": 200,
								"store": {
									"storeId": "bestshop",
									"storeName": "BESTshop"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p039199549619",
								"productName": "T恤 JerryShop【XXH0039】BASIC挑染淨色好搭短TEE (7色) 春吶首發款 漸層染 素面",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/VeA_anVHXt0dtGXz2qqw5Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p039199549619-item-7381xf3x0400x0400-m.jpg",
								"saleRank7": 16,
								"price": 299,
								"store": {
									"storeId": "jerry",
									"storeName": "JERRY衣學院"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0864130329312",
								"productName": "FW 閃電狼熱浪款T恤 白色 短袖 純棉 台灣製",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/8IZIkUozXJ05WC1MQP__LQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0864130329312-item-5459xf3x0600x0600-m.jpg",
								"saleRank7": 16,
								"price": 690,
								"store": {
									"storeId": "flashwolves",
									"storeName": "閃電狼職業電競隊"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0788125840226",
								"productName": "『潮段班』【SD035106】MIT 促銷折扣 涼感衣 排汗衫 夏日親膚必備 素色/多色圓領短袖T恤上衣",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ettOrxGnoFaSvotU7VMowQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0788125840226-item-1989xf3x0400x0400-m.jpg",
								"saleRank7": 15,
								"price": 149,
								"store": {
									"storeId": "trendy",
									"storeName": "潮段班"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0123127570512",
								"productName": "假兩件短袖上衣【F60301】OBI YUAN素面簡約質感短袖棉T共6色",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/_G4ii9zhUyud2KyRiIL0qQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0123127570512-item-1684xf3x0500x0500-m.jpg",
								"saleRank7": 13,
								"price": 233,
								"store": {
									"storeId": "obi-yuan",
									"storeName": "obi yuan 奧比原"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0683110591019",
								"productName": "《PLAYER》【TTA50】   MIT素面圓領短T",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/gAyFXxOzaIE3xVl0E13EcA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0683110591019-item-5880xf3x0500x0500-m.jpg",
								"saleRank7": 13,
								"price": 135,
								"store": {
									"storeId": "player-one",
									"storeName": "player"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0753106013662",
								"productName": "OUTER SPACE SUCK MY 基本款短T(男款-Dick)(女款-Pussy)-白色",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/T2dbSSnxW6kmbuVstv1WUg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0753106013662-item-3353xf3x0500x0500-m.jpg",
								"saleRank7": 13,
								"price": 980,
								"store": {
									"storeId": "outerspace",
									"storeName": "OuterSpace"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0774105429816",
								"productName": "短T Free Shop【QFSZL0001】多色款純色百搭素T圓領棉質短T短袖上衣潮T  情侶款 有大尺碼 S~L",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/UKR18sdkCHIUjaepK7KAqA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0774105429816-item-8281xf3x0440x0440-m.jpg",
								"saleRank7": 13,
								"price": 149,
								"store": {
									"storeId": "free_shop",
									"storeName": "Free Shop"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0864128868543",
								"productName": "FW 閃電狼Oversize 落肩短袖 太空棉 台灣製",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/tbw_BcWJSi3VFU8IOhXOAQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0864128868543-item-1108xf3x0600x0600-m.jpg",
								"saleRank7": 13,
								"price": 650,
								"store": {
									"storeId": "flashwolves",
									"storeName": "閃電狼職業電競隊"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0391106040403",
								"productName": "短T JerryShop【XXH0162】竹節棉淨色好搭短TEE (8色) 素色 T恤 圓領 透氣",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/lueyEuKavBmRv6YxT2Jt9A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0391106040403-item-7614xf3x0400x0400-m.jpg",
								"saleRank7": 12,
								"price": 280,
								"store": {
									"storeId": "jerry",
									"storeName": "JERRY衣學院"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p062998212888",
								"productName": "休閒電繡Best Style短T【KK6695】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ahE07hXeYTn9RJcS40RFPA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p062998212888-item-3870xf3x0450x0450-m.jpg",
								"saleRank7": 12,
								"price": 267,
								"store": {
									"storeId": "a74226",
									"storeName": "小二‧布屋"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p068366788275",
								"productName": "《PLAYER》【TTE457013】   韓版休閒星星字母刷毛T  -黑-",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/PmJKfgPyEHuAEDFRd3TEvw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p068366788275-item-3255xf3x0500x0500-m.jpg",
								"saleRank7": 12,
								"price": 220,
								"store": {
									"storeId": "player-one",
									"storeName": "player"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0864101355094",
								"productName": "FW 閃電狼線風款T恤 短袖 純棉 黑色 台灣製",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/by1HMUD8O5.N49O4ObmbfA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0864101355094-item-6919xf3x0600x0600-m.jpg",
								"saleRank7": 12,
								"price": 690,
								"store": {
									"storeId": "flashwolves",
									"storeName": "閃電狼職業電競隊"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0774110731587",
								"productName": "情侶款 Free Shop【QMD10631】翻玩潮牌可愛小帽champion風格字母運動休閒冠軍短袖上衣短T潮T恤",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/5pKp0CKFsJWMFDOyt5yxLw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0774110731587-item-5118xf3x0440x0440-m.jpg",
								"saleRank7": 11,
								"price": 250,
								"store": {
									"storeId": "free_shop",
									"storeName": "Free Shop"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0774115129540",
								"productName": "短T Free Shop【QFSZL0001】多色款純色百搭素T圓領棉質短T短袖上衣潮T恤 情侶款 有大尺碼 XL~3XL",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/s_gqxKaDqKUdtJHRrxorCg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0774115129540-item-7240xf3x0440x0440-m.jpg",
								"saleRank7": 11,
								"price": 149,
								"store": {
									"storeId": "free_shop",
									"storeName": "Free Shop"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p077481995894",
								"productName": "短T《Free Shop》【QTJT521】日韓風格多彩素色百搭基本款圓領棉質短T短袖上衣潮T‧九色 有大尺碼",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/mA_Zk4NvmywxzZLCkeqKsA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p077481995894-item-8955xf3x0450x0450-m.jpg",
								"saleRank7": 11,
								"price": 149,
								"store": {
									"storeId": "free_shop",
									"storeName": "Free Shop"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0209110250628",
								"productName": "任選兩件290-潮流素色短t【RO-002】(ROVOLETA)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/99OyKEW8QVH.gQ.Asr_PFg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0209110250628-item-4850xf3x0500x0500-m.jpg",
								"saleRank7": 10,
								"price": 145,
								"store": {
									"storeId": "rovoleta",
									"storeName": "ROVOLETA."
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0242130668558",
								"productName": "***限時限量***綜藝玩很大Mr.Player【外套玩T組】黑/白",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/apt7kjDAz5mIxWENgQzTuw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0242130668558-item-8373xf3x1000x1000-m.jpg",
								"saleRank7": 10,
								"price": 1200,
								"store": {
									"storeId": "howkan",
									"storeName": "Howkan商城"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0603100394854",
								"productName": "男吸濕排汗衣/圓領排汗衫/休閒衣/運動衣/短袖T恤 【TOPCOOL吸濕排汗纖維】運動首選",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/C.8CtQrkCJnBYfumrQTO.g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0603100394854-item-6648xf3x0750x0750-m.jpg",
								"saleRank7": 10,
								"price": 293,
								"store": {
									"storeId": "llcd",
									"storeName": "綾羅綢緞"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0753106515114",
								"productName": "OUTER SPACE X DC正義聯盟-變身!蝙蝠俠logo T(台灣限定)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/wiMSCumx1GiOwoPlEqZ.9g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0753106515114-item-4150xf3x0500x0500-m.jpg",
								"saleRank7": 10,
								"price": 1280,
								"store": {
									"storeId": "outerspace",
									"storeName": "OuterSpace"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0753128726699",
								"productName": "OUTER SPACE 彩色色塊電子T",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/1TqdX0WUYr1_v9AOcu3Mzg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0753128726699-item-1385xf3x0700x0700-m.jpg",
								"saleRank7": 10,
								"price": 1180,
								"store": {
									"storeId": "outerspace",
									"storeName": "OuterSpace"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0864109604801",
								"productName": "FW 閃電狼我狼款T恤 短袖 純棉 黑色 台灣製",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/SAkwiu2yRHFihWQBXbXyiw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0864109604801-item-6995xf3x0750x0750-m.jpg",
								"saleRank7": 10,
								"price": 690,
								"store": {
									"storeId": "flashwolves",
									"storeName": "閃電狼職業電競隊"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0946114294992",
								"productName": "STAGEONE SLAM JAM TEE 黑色 / 寶藍色 / 紅色 三色",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/QVf65R6XW.mW_mx4r7A55w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0946114294992-item-9103xf3x1000x1000-m.jpg",
								"saleRank7": 10,
								"price": 490,
								"store": {
									"storeId": "stage",
									"storeName": "STAGE"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0209125973736",
								"productName": "假兩件短袖帽T【BS-J1735】(ROVOLETA)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/hy48oXxvd89zi5CJylv_nQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0209125973736-item-4214xf3x0500x0500-m.jpg",
								"saleRank7": 9,
								"price": 390,
								"store": {
									"storeId": "rovoleta",
									"storeName": "ROVOLETA."
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0209125981561",
								"productName": "任選兩件290-潮流素色短t【RO-002】(ROVOLETA)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/XbG9qpxZeuZFeoKwmmZDuw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0209125981561-item-6863xf3x0500x0500-m.jpg",
								"saleRank7": 9,
								"price": 145,
								"store": {
									"storeId": "rovoleta",
									"storeName": "ROVOLETA."
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p024296637998",
								"productName": "綜藝玩很大Mr.Player【台版玩T】白",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/uyXaVCZi04UYglDZObvbcw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p024296637998-item-5305xf3x1400x0807-m.jpg",
								"saleRank7": 9,
								"price": 500,
								"store": {
									"storeId": "howkan",
									"storeName": "Howkan商城"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0753124670983",
								"productName": "OUTER SPACE X DC正義聯盟巨星大集合T(台灣限定)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/d_WJU5yrSX7UZelk3dB2jw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0753124670983-item-7392xf3x0500x0500-m.jpg",
								"saleRank7": 9,
								"price": 1380,
								"store": {
									"storeId": "outerspace",
									"storeName": "OuterSpace"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0756102417075",
								"productName": "機能T恤速乾防潑水",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/jW_wP0uJhDRJAPvKP5h_iQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0756102417075-item-3490xf3x0600x0600-m.jpg",
								"saleRank7": 9,
								"price": 572,
								"store": {
									"storeId": "zip",
									"storeName": "zip"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0946116124955",
								"productName": "STAGEONE MOTION TEE 黑色 / 紅色 兩色",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/qQ5lDZcsRdT3KIljqUh61A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0946116124955-item-3924xf3x1000x1000-m.jpg",
								"saleRank7": 9,
								"price": 490,
								"store": {
									"storeId": "stage",
									"storeName": "STAGE"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0096107159701",
								"productName": "短袖T恤ManStyle潮流嚴選韓版燙金字母圖騰修身拼接袖圓領短袖T恤上衣男【09B0637】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/bKkCC836xd4k9g3Zgup2kQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0096107159701-item-4838xf3x0400x0400-m.jpg",
								"saleRank7": 8,
								"price": 144,
								"store": {
									"storeId": "manstyle2010",
									"storeName": "Manstyle潮流嚴選"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0242111301959",
								"productName": "綜藝玩很大Mr.Player【特製款白T】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/i5TazxFw9EOoTM2yixF6Rw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0242111301959-item-8318xf3x1000x0861-m.jpg",
								"saleRank7": 8,
								"price": 500,
								"store": {
									"storeId": "howkan",
									"storeName": "Howkan商城"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0242130667883",
								"productName": "***限時限量***綜藝玩很大Mr.Player【外套玩T組】紅/白",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/sN_dAXSzCuxJEMBQbUopCA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0242130667883-item-2223xf3x1000x1000-m.jpg",
								"saleRank7": 8,
								"price": 1200,
								"store": {
									"storeId": "howkan",
									"storeName": "Howkan商城"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0391127728908",
								"productName": "短T JerryShop OVER SIZE 韓國製素面落肩短T(6色) 素色 T恤 圓領 寬袖【FF40069】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/6wCibPrKCUJ5BdG5Cl5LWQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0391127728908-item-5129xf3x0400x0400-m.jpg",
								"saleRank7": 8,
								"price": 280,
								"store": {
									"storeId": "jerry",
									"storeName": "JERRY衣學院"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p062970557715",
								"productName": "短袖T恤韓版簡約休閒素面草寫英文短T【JJ636】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/hij7PbLa9y1ufaIBnrYqLw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p062970557715-item-5570xf3x0450x0450-m.jpg",
								"saleRank7": 8,
								"price": 267,
								"store": {
									"storeId": "a74226",
									"storeName": "小二‧布屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0753105271037",
								"productName": "OUTER SPACE X DC正義聯盟-超人下班T(台灣限定)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/QyupVOgY9v2EX8ioaKLeqw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0753105271037-item-8752xf3x0500x0500-m.jpg",
								"saleRank7": 8,
								"price": 980,
								"store": {
									"storeId": "outerspace",
									"storeName": "OuterSpace"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0753107039906",
								"productName": "OUTER SPACE 小丑頭logo素T(黑/紫)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/9lj30eq21jSg.HpEsj0zkw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0753107039906-item-6798xf3x0500x0500-m.jpg",
								"saleRank7": 8,
								"price": 780,
								"store": {
									"storeId": "outerspace",
									"storeName": "OuterSpace"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0753118572325",
								"productName": "OUTER SPACE X UnderLover T(白/黑)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/wlfFq5hpM.9lClMgeiVIQA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0753118572325-item-7766xf3x0500x0500-m.jpg",
								"saleRank7": 8,
								"price": 1080,
								"store": {
									"storeId": "outerspace",
									"storeName": "OuterSpace"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0774105434106",
								"productName": "短T Free Shop【QFSZL0001】多色款純色百搭素T圓領棉質短T短袖上衣潮T  情侶款 有大尺碼 XL~3XL",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/eEO.gmt97.arQDIZLGL7ZA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0774105434106-item-7230xf3x0440x0440-m.jpg",
								"saleRank7": 8,
								"price": 149,
								"store": {
									"storeId": "free_shop",
									"storeName": "Free Shop"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0774110731663",
								"productName": "情侶款 Free Shop【QMD10631】翻玩潮牌可愛小帽champion風格字母運動休閒冠軍短袖上衣短T潮T恤",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/esdJRcb9S0Priiq.GgLFig--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0774110731663-item-2770xf3x0440x0440-m.jpg",
								"saleRank7": 8,
								"price": 250,
								"store": {
									"storeId": "free_shop",
									"storeName": "Free Shop"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0774127456825",
								"productName": "Free Shop 多色100%純棉舒適百搭男女圓領短袖素T 歐美日韓超夯 情侶裝短T 有大尺碼  【QFSNL0857】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/BFa_2wBAIMtt8EQAnoN77A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0774127456825-item-5771xf3x0440x0440-m.jpg",
								"saleRank7": 8,
								"price": 250,
								"store": {
									"storeId": "free_shop",
									"storeName": "Free Shop"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0992111676437",
								"productName": "男t恤 簡約簽名印花短袖t恤（X1009）★MagicMan★預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/qA8yazYqLhv4.GSeV4fgEg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0992111676437-item-9741xf3x0600x0600-m.jpg",
								"saleRank7": 8,
								"price": 149,
								"store": {
									"storeId": "magicman",
									"storeName": "Magic Man"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p009652385363",
								"productName": "ManStyle潮流嚴選限時五折殺99初夏首爾街頭Colorful糖果短袖POLO衫【A1B5380】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/.98n3XXwwY5MVHP6iTp7Mg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p009652385363-item-1954xf3x0400x0400-m.jpg",
								"saleRank7": 18,
								"price": 99,
								"store": {
									"storeId": "manstyle2010",
									"storeName": "Manstyle潮流嚴選"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p094689790886",
								"productName": "STAGE POLO SHIRT  (長版)  黑色/白色  兩色",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/CPTtDKECDFls05PFOZVgOQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p094689790886-item-6874xf3x1000x1000-m.jpg",
								"saleRank7": 16,
								"price": 490,
								"store": {
									"storeId": "stage",
									"storeName": "STAGE"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0992106021041",
								"productName": "男裝 韓版立領短袖polo衫 短褲 運動套裝（X760）★MagicMan★預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/vIK_n4T2gvYxbElPms6QsA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0992106021041-item-8498xf3x0600x0600-m.jpg",
								"saleRank7": 12,
								"price": 425,
								"store": {
									"storeId": "magicman",
									"storeName": "Magic Man"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0096111002395",
								"productName": "男裝上衣修身撞色刺繡立領短袖POLO衫男【09P0012】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/0eUa.Eaxs8U7RvKCvNZEZQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0096111002395-item-3881xf3x0400x0400-m.jpg",
								"saleRank7": 7,
								"price": 267,
								"store": {
									"storeId": "manstyle2010",
									"storeName": "Manstyle潮流嚴選"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p062928645182",
								"productName": "小二．布屋 【NQHU001】馬卡龍質感多彩POLO衫(S、M、L賣場)-13色 現+預",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/qLtPgmneXqjLQFznal_1zA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p062928645182-item-6921xf3x0450x0450-m.jpg",
								"saleRank7": 7,
								"price": 267,
								"store": {
									"storeId": "a74226",
									"storeName": "小二‧布屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0553129672496",
								"productName": "短袖純棉 / 藍色 / POLO衫 - Levis",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/a3e9.OmgaReHU0PZGYu1Ug--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0553129672496-item-3880xf3x1000x1000-m.jpg",
								"saleRank7": 6,
								"price": 903,
								"store": {
									"storeId": "levi",
									"storeName": "Levi's官方旗艦店"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0391122913068",
								"productName": "短T JerryShop 經典不敗美國純棉POLO衫(3色) 素色 T恤 圓領【XH70052】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ushXrt3m47FV2deVk2JVOQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0391122913068-item-3561xf3x0400x0400-m.jpg",
								"saleRank7": 5,
								"price": 280,
								"store": {
									"storeId": "jerry",
									"storeName": "JERRY衣學院"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p059870903953",
								"productName": "出清商品【ATJBB00001】出清商品 . 限量隨機福袋飾品‧賣場商品‧隨機出清價‧售完為止",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/UwuGyBwaiZmFfXu3YQdYZg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p059870903953-item-1502xf3x0400x0400-m.jpg",
								"saleRank7": 5,
								"price": 234,
								"store": {
									"storeId": "taiji19810829",
									"storeName": "TAIJI"
								}
							}
						}]
					}, {
						"categoryName": "傢俱收納熱銷榜",
						"storeRanks": [{
							"storeId": "tlw",
							"storeName": "特力屋"
						}, {
							"storeId": "cozy97",
							"storeName": "完美主義居家生活館"
						}, {
							"storeId": "hd",
							"storeName": "H&D 東稻家居"
						}, {
							"storeId": "ninedollars",
							"storeName": "九元生活百貨股份有限公司"
						}, {
							"storeId": "dayneeds",
							"storeName": "dayneeds 收納生活館"
						}, {
							"storeId": "cozyrich99",
							"storeName": "收納專科"
						}, {
							"storeId": "mrfurniture",
							"storeName": "澄境居家美學概念館"
						}, {
							"storeId": "hopma",
							"storeName": "Hopma 居家生活館"
						}, {
							"storeId": "bennis",
							"storeName": "班尼斯國際名床"
						}, {
							"storeId": "samnaya",
							"storeName": "生活美學"
						}, {
							"storeId": "muji",
							"storeName": "MUJI無印良品"
						}, {
							"storeId": "amart",
							"storeName": "愛買線上購物"
						}, {
							"storeId": "buyjm",
							"storeName": "百嘉美居家生活"
						}, {
							"storeId": "richome",
							"storeName": "richome 理想生活"
						}, {
							"storeId": "view8886",
							"storeName": "旺寶百貨"
						}, {
							"storeId": "framatw",
							"storeName": "收納屋DIY組合傢俱"
						}, {
							"storeId": "hola",
							"storeName": "特力和樂 HOLA"
						}, {
							"storeId": "asap888",
							"storeName": "ASAP 全球購"
						}, {
							"storeId": "amos.myhome",
							"storeName": "Amos亞摩斯生活工坊"
						}, {
							"storeId": "creesor",
							"storeName": "creesor"
						}, {
							"storeId": "kihome",
							"storeName": "JL精品工坊居家美學"
						}, {
							"storeId": "wuming6688",
							"storeName": "無名商城"
						}, {
							"storeId": "hmk",
							"storeName": "創意巴巴全方位購物網"
						}, {
							"storeId": "happylife",
							"storeName": "快樂生活網"
						}, {
							"storeId": "jr8366645",
							"storeName": "JR創意生活"
						}, {
							"storeId": "yuda",
							"storeName": "YUDA生活美學家具"
						}],
						"productRanks": [{
							"rankStatus": "in",
							"product": {
								"productId": "p067772307784",
								"productName": "『無名』 第二代 韓版 三鞋位 防水 鞋袋 收納袋 收納箱 旅行袋 收納包 拖鞋 夾腳拖 H08120",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/yAx2Vn9PXjEmNLLq3bXJrQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p067772307784-item-9422xf3x0600x0600-m.jpg",
								"saleRank7": 45,
								"price": 105,
								"store": {
									"storeId": "wuming6688",
									"storeName": "無名商城"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p047142725019",
								"productName": "電腦椅【I0049】厚座高靠背網辦公椅(附腰墊) /四色任選/辦公用品/辦公椅/居家家具 完美主義",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/EYvnV0gQd9IZtDvOelHI3A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p047142725019-item-8415xf3x0600x0600-m.jpg",
								"saleRank7": 34,
								"price": 943,
								"store": {
									"storeId": "cozy97",
									"storeName": "完美主義居家生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p065347125935",
								"productName": "沙發床 三人沙發 Matisse 瑪諦斯簡約皮質沙發床【H＆D DESIGN】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/hg2W1G3_bea7lUyB6jCGcQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p065347125935-item-2894xf3x0600x0600-m.jpg",
								"saleRank7": 24,
								"price": 2699,
								"store": {
									"storeId": "hd",
									"storeName": "H&D 東稻家居"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0647118007132",
								"productName": "KEYWAY 愛家抽屜整理箱(K-1045 )",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/BiXvL_6uDgMzS0V5GH.y6g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0647118007132-item-8260xf3x0370x0370-m.jpg",
								"saleRank7": 24,
								"price": 442,
								"store": {
									"storeId": "tlw",
									"storeName": "特力屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p064780236213",
								"productName": "【特力屋】傑森方几-黑",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/k8gurC1uowXzLe.1af.d1Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p064780236213-item-2352xf3x0370x0370-m.jpg",
								"saleRank7": 23,
								"price": 317,
								"store": {
									"storeId": "tlw",
									"storeName": "特力屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p064780225243",
								"productName": "【特力屋】高級鍍鉻四層架 90X35X160",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/hjhIrg8czVvpmdEePYVzFg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p064780225243-item-7305xf3x0370x0370-m.jpg",
								"saleRank7": 22,
								"price": 666,
								"store": {
									"storeId": "tlw",
									"storeName": "特力屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p048583204578",
								"productName": "【九元生活百貨】聯府 RC-651 大銀座椅 板凳 塑膠椅 RC651",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Plb12Mv4TtqTZh7ubM9jMg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048583204578-item-9757xf3x0500x0500-m.jpg",
								"saleRank7": 21,
								"price": 145,
								"store": {
									"storeId": "ninedollars",
									"storeName": "九元生活百貨股份有限公司"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p071429746570",
								"productName": "收納屋多彩三隔空櫃/收納櫃&DIY組合傢俱~新樣式~免運費",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Xfcn9.noCnVrgVIRgSy_Vg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p071429746570-item-0539xf3x0500x0500-m.jpg",
								"saleRank7": 21,
								"price": 274,
								"store": {
									"storeId": "framatw",
									"storeName": "收納屋DIY組合傢俱"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0471106181588",
								"productName": "收納架 置物架 廚房架【J0108】三層沖孔烤漆萬用推車 MIT台灣製 完美主義",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/laRABUT.NdU.TtIa2AOUSQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0471106181588-item-0123xf3x0600x0600-m.jpg",
								"saleRank7": 17,
								"price": 399,
								"store": {
									"storeId": "cozy97",
									"storeName": "完美主義居家生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p047184980935",
								"productName": "整理箱 收納櫃 斗櫃【Q0039】BOX木天板衣物抽屜收納櫃四層 外銷日本款 完美主義",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/HMkKz.quiUETdg8fhho_xg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p047184980935-item-7632xf3x0600x0600-m.jpg",
								"saleRank7": 16,
								"price": 990,
								"store": {
									"storeId": "cozy97",
									"storeName": "完美主義居家生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p048584926053",
								"productName": "【九元生活百貨】聯府 RO-010 朝代10L圓型垃圾桶 RO010",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/jH5gx.n9fxE1oeFlIpvA0A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048584926053-item-2559xf3x0500x0500-m.jpg",
								"saleRank7": 14,
								"price": 170,
								"store": {
									"storeId": "ninedollars",
									"storeName": "九元生活百貨股份有限公司"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0622106300926",
								"productName": "組合衣櫃  (六色)【超大三排加寬加高8格防塵衣櫥】鞋櫃 收納櫃 置物架 衣架 衣物收納箱",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ua4BaqxWybd_VAfKS0.eOg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0622106300926-item-2489xf3x0790x0790-m.jpg",
								"saleRank7": 14,
								"price": 398,
								"store": {
									"storeId": "view8886",
									"storeName": "旺寶百貨"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p064780218076",
								"productName": "【特力屋】GT-095加州抽屜整理箱",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/JxH.i0VyX6ifNNLWKfcKEw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p064780218076-item-7041xf3x0370x0370-m.jpg",
								"saleRank7": 14,
								"price": 176,
								"store": {
									"storeId": "tlw",
									"storeName": "特力屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0486126994760",
								"productName": "第2代木質DIY化妝鏡置物架(1入) 兩色可選【小三美日】美妝保養品收納盒",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/cVgwKZQmmtVHSOVkiTGyZQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0486126994760-item-3565xf3x0600x0600-m.jpg",
								"saleRank7": 14,
								"price": 290,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0861106182077",
								"productName": "收納架 置物架 廚房架【J0108】三層沖孔烤漆萬用推車 MIT台灣製  收納專科",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/aukLJR7E18K4E_9JO7JNZw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0861106182077-item-9122xf3x0600x0600-m.jpg",
								"saleRank7": 13,
								"price": 399,
								"store": {
									"storeId": "cozyrich99",
									"storeName": "收納專科"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p064780226540",
								"productName": "【特力屋】JQL850 特大其林五層櫃(附輪)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Vge_Fb8f9PCXssGCyFE5iQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p064780226540-item-7633xf3x0370x0370-m.jpg",
								"saleRank7": 12,
								"price": 1249,
								"store": {
									"storeId": "tlw",
									"storeName": "特力屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p047170378887",
								"productName": "化妝品收納 收納櫃 立鏡 【Q0100】邊桌化妝品收納車(小)  完美主義",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Bv8.WUcR1h2s_TQtipNrQA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p047170378887-item-0231xf3x0600x0600-m.jpg",
								"saleRank7": 12,
								"price": 2480,
								"store": {
									"storeId": "cozy97",
									"storeName": "完美主義居家生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p065355514445",
								"productName": "沙發 L型 布沙發 桑妮亮彩舒適L型沙發(皇家藍/5色)【H&D DESIGN 】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/WWPFo1os_4cvIs2hwk9SXg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p065355514445-item-8119xf3x0600x0600-m.jpg",
								"saleRank7": 11,
								"price": 7225,
								"store": {
									"storeId": "hd",
									"storeName": "H&D 東稻家居"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0305113692435",
								"productName": "PEVA防水防塵立體衣物收納袋 (大款)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xLA4uUZ5sRQ2K1qYauR.HQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0305113692435-item-1569xf3x0600x0600-m.jpg",
								"saleRank7": 11,
								"price": 148,
								"store": {
									"storeId": "sopretty",
									"storeName": "77美妝"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p025997705362",
								"productName": "日光城。可視款三格衣物收納箱，立體整理袋整理箱收納盒收納箱收納櫃收納籃居家收納幫手",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/DpiU.hWH0c0Rb9EAbtFgOQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p025997705362-item-5298xf3x0600x0600-m.jpg",
								"saleRank7": 11,
								"price": 120,
								"store": {
									"storeId": "sunlightcity",
									"storeName": "日光城網路商店"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0471130269042",
								"productName": "辦公椅 書桌椅 電腦椅【I0207-A】洛伊頭靠T扶手電腦椅(PU枕)6色 MIT台灣製 完美主義",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/fAw9QbUW8qjYQh7gWSdS3A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0471130269042-item-0013xf3x0600x0600-m.jpg",
								"saleRank7": 11,
								"price": 1499,
								"store": {
									"storeId": "cozy97",
									"storeName": "完美主義居家生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p047149827130",
								"productName": "螢幕架【I0029】高質感LCD螢幕架*三色任選 電腦桌/桌上架 完美主義",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ClOdejU45N9PeAc8YkSmbA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p047149827130-item-1859xf3x0600x0600-m.jpg",
								"saleRank7": 11,
								"price": 303,
								"store": {
									"storeId": "cozy97",
									"storeName": "完美主義居家生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p022863311726",
								"productName": "《Hopma》新十層鞋櫃-三色可選",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Tru9A2qOC7S7ahZL96D9_Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p022863311726-item-3917xf3x0600x0600-m.jpg",
								"saleRank7": 10,
								"price": 799,
								"store": {
									"storeId": "hopma",
									"storeName": "Hopma 居家生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0305113693089",
								"productName": "PEVA防水防塵立體衣物收納袋 (小款)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xrHDZhA.uhSMiuaD.n17PA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0305113693089-item-4179xf3x0750x0750-m.jpg",
								"saleRank7": 10,
								"price": 130,
								"store": {
									"storeId": "sopretty",
									"storeName": "77美妝"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p047157647877",
								"productName": "穿鞋椅 鞋櫃 休閒椅【Q0048】原創休閒穿鞋椅(兩色) 完美主義",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/k3TM4KWLNCiKg.RHAO3kOA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p047157647877-item-0358xf3x0600x0600-m.jpg",
								"saleRank7": 10,
								"price": 510,
								"store": {
									"storeId": "cozy97",
									"storeName": "完美主義居家生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p048582455238",
								"productName": "【九元生活百貨】聯府 UT-31 山本收納盒 置物 收納 UT31",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/bXg_mYPAHoGEqK.LBOkkaw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048582455238-item-3649xf3x0500x0500-m.jpg",
								"saleRank7": 10,
								"price": 150,
								"store": {
									"storeId": "ninedollars",
									"storeName": "九元生活百貨股份有限公司"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0647108108950",
								"productName": "Hopma 日式單門櫃(黃木紋)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/V6Y4t0DilX7uI03SIsqxSQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0647108108950-item-3007xf3x0370x0370-m.jpg",
								"saleRank7": 10,
								"price": 291,
								"store": {
									"storeId": "tlw",
									"storeName": "特力屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p064780213251",
								"productName": "【特力屋】K098-1白色抽屜整理箱",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ztktJAyGJTGWSrIjSapFGw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p064780213251-item-7877xf3x0370x0370-m.jpg",
								"saleRank7": 10,
								"price": 442,
								"store": {
									"storeId": "tlw",
									"storeName": "特力屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p077513322005",
								"productName": "【Keyway】P5-0038全家3入鞋盒",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/9Gkv.Hx.H_QpJimGs7.2fA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p077513322005-item-3102xf3x0539x0539-m.jpg",
								"saleRank7": 10,
								"price": 303,
								"store": {
									"storeId": "prezdollars",
									"storeName": "大樂購物中心"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p03361643830",
								"productName": "[YUDA 家具網] 米蘭風情 米蘭椅 西餐椅/下午茶椅(黑色/米白色)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/hgurxgbzbgl93p8udXug1w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p03361643830-item-3887xf3x0600x0600-m.jpg",
								"saleRank7": 10,
								"price": 832,
								"store": {
									"storeId": "yuda",
									"storeName": "YUDA生活美學家具"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p047199709652",
								"productName": "電腦桌 書桌【I0036】ROMERO可調式層架電腦桌(兩色) MIT台灣製 完美主義",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/GwnMeOKuOEkhaSBEl4mL9w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p047199709652-item-2367xf3x1000x1000-m.jpg",
								"saleRank7": 10,
								"price": 980,
								"store": {
									"storeId": "cozy97",
									"storeName": "完美主義居家生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0649128442823",
								"productName": "餐椅 / 椅子 / 韋德 咖啡皮餐椅 / Outoca 奧得卡",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/w5rKHFRtEusgMzjJybG4xg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0649128442823-item-5601xf3x0600x0600-m.jpg",
								"saleRank7": 10,
								"price": 1134,
								"store": {
									"storeId": "outoca",
									"storeName": "OUTOCA居家生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p067085120277",
								"productName": "KEYWAY RC731大團圓椅3色36.8*36.8*47C",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/hsufeEgtAw43_FrOz7qhSQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p067085120277-item-3243xf3x0500x0500-m.jpg",
								"saleRank7": 10,
								"price": 140,
								"store": {
									"storeId": "amart",
									"storeName": "愛買線上購物"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p060227890257",
								"productName": "超大容量DIY豪華版十層鞋架10層鞋櫃收納置物架可分1~10層(附防塵套)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/2zbT5.3Y7Nm.AmrT.VhhWA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p060227890257-item-6143xf3x0600x0450-m.jpg",
								"saleRank7": 9,
								"price": 329,
								"store": {
									"storeId": "japod",
									"storeName": "Japod國際購物網"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0647107476738",
								"productName": "FINE抽屜式整理箱 LF3401 45.6x34x20.5cm",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/L2ZxUq2VoTibzmgNmpoNkA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0647107476738-item-4888xf3x0370x0370-m.jpg",
								"saleRank7": 9,
								"price": 440,
								"store": {
									"storeId": "tlw",
									"storeName": "特力屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p064780213268",
								"productName": "【特力屋】K098-2雙抽屜整理箱-白色",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/IMbYlOiRwJpC0vIGL_VDmA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p064780213268-item-9148xf3x0370x0370-m.jpg",
								"saleRank7": 9,
								"price": 486,
								"store": {
									"storeId": "tlw",
									"storeName": "特力屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p064780228345",
								"productName": "【特力屋】新型KETER塑鋼五層櫃H177W65D45CM",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/AF39c3tr8W5IJZ3Qlkg5bA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p064780228345-item-6026xf3x0370x0370-m.jpg",
								"saleRank7": 9,
								"price": 3399,
								"store": {
									"storeId": "tlw",
									"storeName": "特力屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0989118642875",
								"productName": "1111購物狂歡節！鐵架~90×46×150四層架/置物架/收納架/鍍鉻架/波浪架/書架/鞋架/展示架",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/MAJH.63NIF.8YvtJDMPBSw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0989118642875-item-0780xf3x1287x1371-m.jpg",
								"saleRank7": 9,
								"price": 683,
								"store": {
									"storeId": "lin201088",
									"storeName": "奇意生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p047153708499",
								"productName": "置物架【E0004】日式烤漆馬桶架(黑色) 浴室架 完美主義",
								"largeMainImageUrl": "",
								"saleRank7": 9,
								"price": 0,
								"store": {
									"storeId": "cozy97",
									"storeName": "完美主義居家生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p038568087024",
								"productName": "【JL精品工坊】高機能主機架(二色可選)工作桌/螢幕架/桌上架/電腦/桌鏡/穿衣鏡",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/mTkk265WjwDg7DGzZDnGgQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p038568087024-item-0958xf3x0600x0600-m.jpg",
								"saleRank7": 9,
								"price": 290,
								"store": {
									"storeId": "kihome",
									"storeName": "JL精品工坊居家美學"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p026641366645",
								"productName": "【班尼斯國際名床】~【雙人5x6.2尺x5cm】壹百萬馬來西亞製正品保證‧頂級100%天然乳膠床墊",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/VlSqTPOuYCLQ6Uh_XPseeg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p026641366645-item-4520xf3x0600x0488-m.jpg",
								"saleRank7": 8,
								"price": 4284,
								"store": {
									"storeId": "bennis",
									"storeName": "班尼斯國際名床"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0070121358363",
								"productName": "簡易衣柜學生宿舍衣櫥布藝小號單人 加固加粗組裝折疊布衣柜 locn",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/YfvSTL.uoV4vcRGITvmOCA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0070121358363-item-9166xf3x0750x0750-m.jpg",
								"saleRank7": 8,
								"price": 455,
								"store": {
									"storeId": "live",
									"storeName": "時尚家居館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p007668934842",
								"productName": "【dayneeds】120*45*18鐵架用雙彩衣櫥布套",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/LI3aI04d5gMk0FBxAyakBQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p007668934842-item-2146xf3x0800x0800-m.jpg",
								"saleRank7": 8,
								"price": 250,
								"store": {
									"storeId": "dayneeds",
									"storeName": "dayneeds 收納生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p007687371980",
								"productName": "【dayneeds】90*45*18鐵架用雙彩衣櫥布套",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/PvEa8F9v1jMzH_96cK82Zw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p007687371980-item-4783xf3x0800x0800-m.jpg",
								"saleRank7": 8,
								"price": 200,
								"store": {
									"storeId": "dayneeds",
									"storeName": "dayneeds 收納生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0414117305264",
								"productName": "收納櫃 置物櫃 【TAA003】創意空間三層開放櫃 Amos",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/kHcW0VdG_JlIruDvvo3f3w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0414117305264-item-0907xf3x0360x0360-m.jpg",
								"saleRank7": 8,
								"price": 355,
								"store": {
									"storeId": "amos.myhome",
									"storeName": "Amos亞摩斯生活工坊"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p062297765532",
								"productName": "組合鞋架【六層單排DIY鞋架(含頂層)】防塵鞋架 鞋櫃 鞋子收納",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/K2DvJ4_rj8jFaR5xAvTZYQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p062297765532-item-6366xf3x0790x0790-m.jpg",
								"saleRank7": 8,
								"price": 269,
								"store": {
									"storeId": "view8886",
									"storeName": "旺寶百貨"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p075563235386",
								"productName": "【居家cheaper】黑金剛 46X91X180CM四層置物架，烤黑/波浪架/收納架/倉儲架/鐵力式架",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ES5F7pPRLfDnFt1oYjJQGw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p075563235386-item-7493xf3x1000x1000-m.jpg",
								"saleRank7": 8,
								"price": 810,
								"store": {
									"storeId": "wocgsg",
									"storeName": "居家cheaper"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p086163937802",
								"productName": "櫃子 收納櫃 書櫃 IN BOX【Q0028】漾采粉嫩三層空櫃(白色)  COZY",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/exKYEBF9BdlhsJ3YHP29zw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p086163937802-item-9091xf3x0600x0600-m.jpg",
								"saleRank7": 8,
								"price": 299,
								"store": {
									"storeId": "cozyrich99",
									"storeName": "收納專科"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0986124223297",
								"productName": "◄ 生活家精品 ►【A33】藤編款伸縮分層隔板(大) 櫥櫃 支架 免釘 置物 夾層 收納 免釘 宿舍 鞋櫃",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/l7dQLGou6jbJYR1UR_cDUw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0986124223297-item-0769xf3x0550x0550-m.jpg",
								"saleRank7": 8,
								"price": 243,
								"store": {
									"storeId": "life_168",
									"storeName": "生活家精品"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p029678561225",
								"productName": "【悠室屋】凱立KAILI 三層收納置物車(附輪)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/FdYoJMiEsJcbmUtxVhObsA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p029678561225-item-9569xf3x0600x0600-m.jpg",
								"saleRank7": 8,
								"price": 500,
								"store": {
									"storeId": "ud",
									"storeName": "悠室屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p064780213837",
								"productName": "【特力屋】PRO 特選鍍鉻鐵管 120 公分",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/uFgipgD8Mc1IIVI_XMqbYQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p064780213837-item-6603xf3x0370x0370-m.jpg",
								"saleRank7": 8,
								"price": 105,
								"store": {
									"storeId": "tlw",
									"storeName": "特力屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p064793379239",
								"productName": "【特力屋】松木抽牆板14*175*909mm",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/cO8OEu8ecl7PweMb.bDhgA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p064793379239-item-4198xf3x0370x0370-m.jpg",
								"saleRank7": 8,
								"price": 133,
								"store": {
									"storeId": "tlw",
									"storeName": "特力屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0680126204167",
								"productName": "螢幕架【澄境】低甲醛防潑水多功能雙層桌上架 收納架 桌上架 置物架 電腦架 書架 層架 ST015",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/PBSpuzCkfAbkmSHDF37eSw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0680126204167-item-2368xf3x1001x1001-m.jpg",
								"saleRank7": 8,
								"price": 359,
								"store": {
									"storeId": "mrfurniture",
									"storeName": "澄境居家美學概念館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0830111794393",
								"productName": "皮革折疊收納凳可坐收納箱換鞋凳儲物凳玩具收納盒收納椅擱腳凳【TM】 【潮咖旗艦店】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/e.UiOqEE7RArgMTLHsdqZQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0830111794393-item-2604xf3x0401x0401-m.jpg",
								"saleRank7": 8,
								"price": 397,
								"store": {
									"storeId": "kuka-3",
									"storeName": "潮咖旗艦店"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p047154619856",
								"productName": "沙發椅 和室椅 座墊【M0018】頭靠舒壓多用途和室椅 完美主義",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/sdH.9c5Qr4YRB2eAnVgZFQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p047154619856-item-4882xf3x1000x1000-m.jpg",
								"saleRank7": 7,
								"price": 789,
								"store": {
									"storeId": "cozy97",
									"storeName": "完美主義居家生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p049445927097",
								"productName": "【RICHOME】《弗雷德桌上架-4色》螢幕架/鍵盤/電腦桌/書桌/辦公椅/書架/鞋櫃/衣櫥/置物架",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/6yUXyl4_7gsPw5NdlDPKvA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p049445927097-item-4392xf3x0500x0500-m.jpg",
								"saleRank7": 7,
								"price": 149,
								"store": {
									"storeId": "richome",
									"storeName": "richome 理想生活"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0776130635029",
								"productName": "低反發坐墊 吐司",
								"largeMainImageUrl": "",
								"saleRank7": 6,
								"price": 0,
								"store": {
									"storeId": "nitori",
									"storeName": "宜得利家居"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p065342426706",
								"productName": "日式透氣三線3M防潑水3.5尺單人獨立筒床墊【H＆D DESIGN】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/4KfK7kORKtHnH9XxgkaJ6Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p065342426706-item-1093xf3x0600x0600-m.jpg",
								"saleRank7": 6,
								"price": 2550,
								"store": {
									"storeId": "hd",
									"storeName": "H&D 東稻家居"
								}
							}
						}]
					}, {
						"categoryName": "營養保健熱銷榜",
						"storeRanks": [{
							"storeId": "watsons",
							"storeName": "屈臣氏Watsons"
						}, {
							"storeId": "hilife",
							"storeName": "萊爾富Hi-Life雲端超商"
						}, {
							"storeId": "medfirst",
							"storeName": "杏一健康生活館"
						}, {
							"storeId": "s3",
							"storeName": "小三美日"
						}, {
							"storeId": "oga",
							"storeName": "歐格蘭德 日式美體生活專門店"
						}, {
							"storeId": "drright",
							"storeName": "德瑞健康家"
						}, {
							"storeId": "cosmed",
							"storeName": "康是美藥妝店"
						}, {
							"storeId": "eatandtravel",
							"storeName": "飲食生活家"
						}, {
							"storeId": "iu",
							"storeName": "i-優"
						}, {
							"storeId": "ankangstore",
							"storeName": "安康藥妝"
						}, {
							"storeId": "bg_shop",
							"storeName": "BG Shop"
						}, {
							"storeId": "oimmortal",
							"storeName": "歐瑞納美保健生活館"
						}, {
							"storeId": "zeusmall",
							"storeName": "宙斯健身"
						}, {
							"storeId": "greencomeshop",
							"storeName": "大醫生技 雲端保健食品的專家"
						}, {
							"storeId": "myuncleshop",
							"storeName": "麥叔叔的店"
						}, {
							"storeId": "amart",
							"storeName": "愛買線上購物"
						}, {
							"storeId": "wellcaretw",
							"storeName": "維康醫療"
						}, {
							"storeId": "hontai",
							"storeName": "宏泰健康生活網"
						}, {
							"storeId": "bg_drug",
							"storeName": "新高橋藥妝"
						}, {
							"storeId": "yanni",
							"storeName": "亞尼活力奇摩購物網"
						}, {
							"storeId": "gily",
							"storeName": "聚美小舖"
						}, {
							"storeId": "pandq",
							"storeName": "專品藥局"
						}, {
							"storeId": "nowfoods",
							"storeName": "健而婷生技"
						}, {
							"storeId": "hbeveryday",
							"storeName": "健康美人窩"
						}, {
							"storeId": "sentosa",
							"storeName": "三多時尚營養美學sentosa"
						}, {
							"storeId": "86shops",
							"storeName": "86小舖"
						}],
						"productRanks": [{
							"rankStatus": "in",
							"product": {
								"productId": "p1024101888523",
								"productName": "亞培 原味安素液(237mlx24入) (箱購) Abbott│飲食男女",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/lZMH_t8sizggrKLUo6jCOw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p1024101888523-item-8911xf3x1000x1000-m.jpg",
								"saleRank7": 129,
								"price": 1395,
								"store": {
									"storeId": "eatandtravel",
									"storeName": "飲食生活家"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0720105482119",
								"productName": "長庚生技頂級冷壓特級椰子油（454g/瓶）【杏一】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/56aaxuTwL2dXO76IGpZdLg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0720105482119-item-1329xf3x0600x0600-m.jpg",
								"saleRank7": 124,
								"price": 342,
								"store": {
									"storeId": "medfirst",
									"storeName": "杏一健康生活館"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p03304109964",
								"productName": "測試商品【946181】白蘭氏傳統雞精12入",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/f1xVHNrDVvfA4zbeoO8d8w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p03304109964-item-9734xf3x0650x0564-m.jpg",
								"saleRank7": 71,
								"price": 540,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0330114142922",
								"productName": "三多金盞花萃取物(含葉黃素)複方軟膠囊50粒",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/c9kF7Bzfs03H0QX0cof9Zw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0330114142922-item-6010xf3x0650x0760-m.jpg",
								"saleRank7": 68,
								"price": 339,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p072063576394",
								"productName": "老協珍熬雞精-常溫版 (42ml*14入/ 單盒) 滴雞精升級版，12/10止【杏一】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/oguiX4S3oQ4ezxdPv9MX.g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p072063576394-item-7603xf3x0600x0600-m.jpg",
								"saleRank7": 67,
								"price": 1305,
								"store": {
									"storeId": "medfirst",
									"storeName": "杏一健康生活館"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p033089261341",
								"productName": "DHC維他命C(30日份)【屈臣氏】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/g0cVNG._j7xrBD7cQJejeA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033089261341-item-6669xf3x0210x0339-m.jpg",
								"saleRank7": 63,
								"price": 153,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p1024101901402",
								"productName": "亞培 安素香草液 (237mlx24入) (箱購) Abbott│飲食男女",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Wcu7CgoZwGpRzF1UCVg1jQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p1024101901402-item-0489xf3x1000x1000-m.jpg",
								"saleRank7": 59,
								"price": 1360,
								"store": {
									"storeId": "eatandtravel",
									"storeName": "飲食生活家"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p033098709784",
								"productName": "DHC維他命B群(30日份)【屈臣氏】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/jGvmV_BPHmYDCGT0yUK6dw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033098709784-item-1159xf3x0600x0600-m.jpg",
								"saleRank7": 58,
								"price": 153,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p027487282895",
								"productName": "【大醫生技】UC-II 第2型膠原蛋白膠囊",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Wfe4tqrqdnnDgm_YeIdljA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p027487282895-item-1216xf3x0750x0750-m.jpg",
								"saleRank7": 45,
								"price": 980,
								"store": {
									"storeId": "greencomeshop",
									"storeName": "大醫生技 雲端保健食品的專家"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p033052913482",
								"productName": "白蘭氏 旭沛人蔘蜆精 60ml 15瓶裝【屈臣氏】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/UXdiSz_hsaW4BfEreZOT1w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033052913482-item-0218xf3x0600x0491-m.jpg",
								"saleRank7": 43,
								"price": 720,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0330115211405",
								"productName": "桂格養氣人蔘雞精-雙效滋補盒裝*68ml*18入",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/hldy9RFv1cgMcqwSkwAV0A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0330115211405-item-0550xf3x0650x0650-m.jpg",
								"saleRank7": 38,
								"price": 769,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p033014991670",
								"productName": "【屈臣氏】紐力活 葡萄糖胺液 946ml",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/m3_fxN4ZU7HsLxjPNQakxQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033014991670-item-6149xf3x0282x0600-m.jpg",
								"saleRank7": 34,
								"price": 999,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0358102219614",
								"productName": "《歐瑞納美》黑豆芝麻膠囊│芝麻素、黑豆(60顆/瓶)新品限時超殺",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xxaxNcbNpC.ubTYWW48_9w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0358102219614-item-4170xf3x0500x0500-m.jpg",
								"saleRank7": 34,
								"price": 369,
								"store": {
									"storeId": "oimmortal",
									"storeName": "歐瑞納美保健生活館"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p027486228095",
								"productName": "大醫生技超量30天份德國GELITA膠原蛋白粉賣瘋了[買3送1 買6送3] 可搭珍珠粉使用",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/DWxf.mABxvnr8ImJe5MLvA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p027486228095-item-6916xf3x0850x0850-m.jpg",
								"saleRank7": 33,
								"price": 580,
								"store": {
									"storeId": "greencomeshop",
									"storeName": "大醫生技 雲端保健食品的專家"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p075861820543",
								"productName": "SUNTORY三得利 Milcolla 蜜露珂娜 30入/盒",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xZti.YpRXXIw3sa3pHU4Ww--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p075861820543-item-7555xf3x1400x1072-m.jpg",
								"saleRank7": 33,
								"price": 1540,
								"store": {
									"storeId": "drright",
									"storeName": "德瑞健康家"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0892122942317",
								"productName": "Dr.Lady達特蕾蒂 易輕窈 30包【BG Shop】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/QF_PNhrExGNcR_bDsNKpjA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0892122942317-item-9497xf3x0500x0500-m.jpg",
								"saleRank7": 32,
								"price": 1496,
								"store": {
									"storeId": "bg_shop",
									"storeName": "BG Shop"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p03304110086",
								"productName": "測試商品【937737】白蘭氏冰糖燕窩70g 6瓶裝(新)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/er2IO1hgUKy46dc.FPeJyw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p03304110086-item-3879xf3x0600x0600-m.jpg",
								"saleRank7": 31,
								"price": 936,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p033052913483",
								"productName": "白蘭氏 養蔘飲 60ml 18入【屈臣氏】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/nsZ2NEUoMX0dReC2SBcVhw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033052913483-item-9479xf3x0650x0650-m.jpg",
								"saleRank7": 28,
								"price": 810,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0089108472976",
								"productName": "Simply 食事熱控酵素錠 / 八青淨空酵素粉 / 夜間代謝酵素錠【PQ 美妝】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/tB679fLtWvbXGSBkQMYYHg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0089108472976-item-6478xf3x0600x0600-m.jpg",
								"saleRank7": 28,
								"price": 599,
								"store": {
									"storeId": "partyqueen",
									"storeName": "PQ 美妝"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p03304110050",
								"productName": "測試商品【915010】白蘭氏活顏馥莓飲14天素顏包(14瓶裝)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/N2KvMnwGlSB05HvI3pPAng--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p03304110050-item-6619xf3x0600x0600-m.jpg",
								"saleRank7": 27,
								"price": 612,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p033098709796",
								"productName": "萊萃美維生素B群 90+30+30粒入【屈臣氏】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Ea.mjqWpzfhtCNfe7fiqrQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033098709796-item-9483xf3x1400x1207-m.jpg",
								"saleRank7": 27,
								"price": 492,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p03304110017",
								"productName": "測試商品【948960】天地合補高單位葡萄糖胺飲60mlx18入",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/XJ6ERYgsb8sQArVLREwlhg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p03304110017-item-0919xf3x0600x0600-m.jpg",
								"saleRank7": 26,
								"price": 939,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p08502101436",
								"productName": "超級胺基酸錠狀食品【約1個月份】~日本進口(歐格蘭德)胺基酸.BCAA.運動.輕盈.母乳.新品",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/a2mLQUQtOQM5Of1Z9dRklA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p08502101436-item-3545xf3x0300x0300-m.jpg",
								"saleRank7": 26,
								"price": 100,
								"store": {
									"storeId": "oga",
									"storeName": "歐格蘭德 日式美體生活專門店"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0670122989542",
								"productName": "桂格養氣人蔘超值組60ml*66【愛買】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/weJ9Ob0Oltnq4dXLSRbPWA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0670122989542-item-9142xf3x0500x0500-m.jpg",
								"saleRank7": 25,
								"price": 2999,
								"store": {
									"storeId": "amart",
									"storeName": "愛買線上購物"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p035847949591",
								"productName": "《歐瑞納美》白高顆精華錠 (約120天份)-新上市特價 (3瓶特惠組)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/raGEaE_0KNdLBe_nfWKHcA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p035847949591-item-6080xf3x0500x0500-m.jpg",
								"saleRank7": 25,
								"price": 245,
								"store": {
									"storeId": "oimmortal",
									"storeName": "歐瑞納美保健生活館"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0664121855550",
								"productName": "皇金4薑黃(買3送1優惠組)  高科技萃取2顆含52.5毫克薑黃素 保持清醒  趕走壞咪呀 促進新陳代謝",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/1xoxLixpRyEJPrxvTZ1hFQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0664121855550-item-9001xf3x0640x0640-m.jpg",
								"saleRank7": 24,
								"price": 2940,
								"store": {
									"storeId": "hbeveryday",
									"storeName": "健康美人窩"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p035864083946",
								"productName": "《歐瑞納美》維他命B群(30顆/瓶)1個月份-限時特價",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/8lMlAZqjmf9Y0f1ANwq3oQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p035864083946-item-4780xf3x0500x0500-m.jpg",
								"saleRank7": 24,
								"price": 99,
								"store": {
									"storeId": "oimmortal",
									"storeName": "歐瑞納美保健生活館"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0150102037855",
								"productName": "倍韻肌醇+葉酸膠囊食品〈加購第二件8折〉【A4715447370055】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/W6RX5id2ZUZxkUTmMJuEEw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0150102037855-item-7912xf3x0414x0414-m.jpg",
								"saleRank7": 23,
								"price": 684,
								"store": {
									"storeId": "yanni",
									"storeName": "亞尼活力奇摩購物網"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p053024730216",
								"productName": "台糖果寡糖400g",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/9OZpJyj__QToG6ktMuOrgA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p053024730216-item-7418xf3x0600x0600-m.jpg",
								"saleRank7": 23,
								"price": 115,
								"store": {
									"storeId": "tfeshop",
									"storeName": "楓康超市網購店"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p075884496771",
								"productName": "台鹽 優青素膠原藤黃果膠囊 30顆/瓶◆德瑞健康家◆",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/5SKz3EObw8BUaZy0kcZQdQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p075884496771-item-8712xf3x0358x0571-m.jpg",
								"saleRank7": 23,
								"price": 280,
								"store": {
									"storeId": "drright",
									"storeName": "德瑞健康家"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0892122942692",
								"productName": "【買4送1】Dr.Lady達特蕾蒂 易輕窈 超值輕盈重磅組【BG Shop】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/OTpZ_80Ktbop5okWils_QA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0892122942692-item-4709xf3x0500x0500-m.jpg",
								"saleRank7": 23,
								"price": 5981,
								"store": {
									"storeId": "bg_shop",
									"storeName": "BG Shop"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p03309770912",
								"productName": "【屈臣氏】白蘭氏頂級冰糖大燕窩禮盒_6瓶裝",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/rdF07RhZbisrKOdTyQJ51w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p03309770912-item-1855xf3x0600x0600-m.jpg",
								"saleRank7": 23,
								"price": 990,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p010354160670",
								"productName": "SUNTORY三得利  比菲德氏菌 + 木寡醣 30入/包【i -優】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/o_Tjtegf1QSoEWqfyVJj_g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p010354160670-item-0528xf3x0440x0440-m.jpg",
								"saleRank7": 22,
								"price": 880,
								"store": {
									"storeId": "iu",
									"storeName": "i-優"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0758118712864",
								"productName": "三多 金盞花萃取物(含葉黃素)複方軟膠囊 100粒/瓶◆德瑞健康家◆",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/RojOcJUtEeOo7_r4VnJ0eg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0758118712864-item-6703xf3x0364x0403-m.jpg",
								"saleRank7": 22,
								"price": 645,
								"store": {
									"storeId": "drright",
									"storeName": "德瑞健康家"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p033030264490",
								"productName": "亞培 安素香草口味(FOS)237ml 24入/箱【屈臣氏】",
								"largeMainImageUrl": "",
								"saleRank7": 21,
								"price": 0,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p035860797756",
								"productName": "《歐瑞納美》珍珠膠原膠囊 (60顆/瓶)(1個月份)-新品限時特價",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/cw.IjEU0Ry6cXL1S_3FeEA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p035860797756-item-3577xf3x0500x0500-m.jpg",
								"saleRank7": 21,
								"price": 299,
								"store": {
									"storeId": "oimmortal",
									"storeName": "歐瑞納美保健生活館"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0150102032219",
								"productName": "《紐萊特》威立鋒Maca馬卡複方膠囊食品(冬蟲夏草+鋅) 〈加購第二件8折〉【A4715447370109】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/emE6IR099dGnZt_Lfd91ow--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0150102032219-item-1532xf3x0400x0400-m.jpg",
								"saleRank7": 20,
								"price": 741,
								"store": {
									"storeId": "yanni",
									"storeName": "亞尼活力奇摩購物網"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p07003381220",
								"productName": "◎新高橋藥妝 ◎【九龍齋藤黃果油切梅 180g】S曲線~~~酸酸甜甜好滋味~試吃價~169",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/b8.CQAta_H1rgCEqHLzGdw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p07003381220-item-8412xf3x0500x0500-m.jpg",
								"saleRank7": 20,
								"price": 540,
								"store": {
									"storeId": "bg_drug",
									"storeName": "新高橋藥妝"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p010354160674",
								"productName": "SUNTORY三得利  蜂王乳 + 芝麻明E 120錠/瓶【i -優】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/UiQjCsFUeSdmehvXxRk0jg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p010354160674-item-8195xf3x0700x0700-m.jpg",
								"saleRank7": 20,
								"price": 1740,
								"store": {
									"storeId": "iu",
									"storeName": "i-優"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p03304109961",
								"productName": "測試商品【932981】葡萄王益菌王60粒",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/8R42FgOdf4lqpZYi0_oL3g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p03304109961-item-9712xf3x0378x0600-m.jpg",
								"saleRank7": 19,
								"price": 499,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0664123802077",
								"productName": "【買2瓶送1包】皇金4薑黃-開運版 每瓶90裝 高科技萃取2顆含52.5毫克薑黃素 保持清醒  促進新陳代謝",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/pZU7Z_whHmcBegkaYW29aA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0664123802077-item-5969xf3x1400x1400-m.jpg",
								"saleRank7": 19,
								"price": 2760,
								"store": {
									"storeId": "hbeveryday",
									"storeName": "健康美人窩"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p08501501025",
								"productName": "日本《Ogaland 歐格蘭德》甲殼素錠狀食品 【約1個月份】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/CGTCArD.lAkCiCzLnjr_JQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p08501501025-item-2605xf3x0400x0400-m.jpg",
								"saleRank7": 19,
								"price": 366,
								"store": {
									"storeId": "oga",
									"storeName": "歐格蘭德 日式美體生活專門店"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p073066275931",
								"productName": "亞培小安素強護菁選均衡即飲配方237ml *24罐   *維康",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/PhLNr1qpblJXEymluGV4VQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p073066275931-item-8719xf3x0600x0600-m.jpg",
								"saleRank7": 18,
								"price": 1360,
								"store": {
									"storeId": "wellcaretw",
									"storeName": "維康醫療"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p027486230760",
								"productName": "大醫生技左旋精胺酸(L-arginine) 網路特惠買3送1買6送3 精氨酸助一氧化氮生成 提振精神好幫手",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/0kun1d7dIutSbCClX_NYiw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p027486230760-item-2157xf3x0750x0750-m.jpg",
								"saleRank7": 18,
								"price": 480,
								"store": {
									"storeId": "greencomeshop",
									"storeName": "大醫生技 雲端保健食品的專家"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p03304110021",
								"productName": "測試商品【965313】桂格玫瑰四物飲120ML 6瓶裝",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/DsPBoeXblhv4fRkANpbTSw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p03304110021-item-3365xf3x0600x0600-m.jpg",
								"saleRank7": 18,
								"price": 269,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0330103147312",
								"productName": "白蘭氏紅膠原青春飲14入【屈臣氏】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/67LB8eVgrh5uy5THrmem2A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0330103147312-item-4963xf3x0600x0600-m.jpg",
								"saleRank7": 18,
								"price": 936,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p033230761617",
								"productName": "《第二件5折》華齊堂K-1頂級奈米珍珠粉膠囊(120粒/瓶)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/8sSEw.gEZqXKfpHBG9pz9w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033230761617-item-1027xf3x0490x0498-m.jpg",
								"saleRank7": 18,
								"price": 1037,
								"store": {
									"storeId": "justcome",
									"storeName": "家適康生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p024684728398",
								"productName": "fitizen 有酵習慣 1包 (117粒)   【聚美小舖】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ab8WiU9hJQVbKfICmDcpEQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p024684728398-item-9397xf3x0600x0600-m.jpg",
								"saleRank7": 17,
								"price": 485,
								"store": {
									"storeId": "gily",
									"storeName": "聚美小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p033010020625",
								"productName": "【屈臣氏】白蘭氏 五味子芝麻素_120粒",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/OZaI.FeOCPkJs6dB8Iu1Yw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033010020625-item-0752xf3x0650x0386-m.jpg",
								"saleRank7": 17,
								"price": 630,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0700103533844",
								"productName": "買3送1~自然革命 安敏樂 限量組【新高橋藥妝】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/_weBh_2AlHm4zFo2l6YwNg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0700103533844-item-5337xf3x0500x0500-m.jpg",
								"saleRank7": 17,
								"price": 4470,
								"store": {
									"storeId": "bg_drug",
									"storeName": "新高橋藥妝"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0051128767200",
								"productName": "奇亞籽 500G大包裝  鼠尾草籽 CHIA SEED 奇異子【菓青市集】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/FvJXxM1_02foINKfdFOSYA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0051128767200-item-8210xf3x0640x0640-m.jpg",
								"saleRank7": 17,
								"price": 249,
								"store": {
									"storeId": "greenmarket",
									"storeName": "菓青市集GreenMarket"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p033040242124",
								"productName": "DHC 綜合維他命 (30日份)【屈臣氏】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/YHAPfaSB.yIPi8D60.Eyow--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033040242124-item-3469xf3x0600x0600-m.jpg",
								"saleRank7": 17,
								"price": 221,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p035858802428",
								"productName": "新品限時超殺-《懶人夜間美體法》多重胺基酸膠囊 (60顆/瓶) (約1個月份)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/C0YgGVBxFaw4aS7NUkrNSQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p035858802428-item-8851xf3x0500x0500-m.jpg",
								"saleRank7": 16,
								"price": 279,
								"store": {
									"storeId": "oimmortal",
									"storeName": "歐瑞納美保健生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0368113693226",
								"productName": "【即期良品 】紅薑黃先生 100顆/瓶",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/kDOQCVk2D3CYmlsO9N4tDQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0368113693226-item-2772xf3x0800x0800-m.jpg",
								"saleRank7": 16,
								"price": 500,
								"store": {
									"storeId": "babyoushop",
									"storeName": "babyou姊妹淘"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0088130823896",
								"productName": "【iVENOR】獨家日本專利二代強效塑崩錠60錠 效期2019【淨妍美肌】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/UdiP7dtoh98nre6EvwaSzA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0088130823896-item-3774xf3x0450x0463-m.jpg",
								"saleRank7": 15,
								"price": 555,
								"store": {
									"storeId": "ap",
									"storeName": "淨妍美肌"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p048683956432",
								"productName": "SUNTORY 三得利 Milcolla 次世代蜜露珂娜 膠原蛋白(30包盒裝)【小三美日】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/dtWrdOzhx.LtoNwgFK_MjA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048683956432-item-0013xf3x0600x0600-m.jpg",
								"saleRank7": 15,
								"price": 1690,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p066244835790",
								"productName": "易珈生技 纖Q好手藝 紅豆水/綠豆水/薏仁水 30天份 沖泡飲品/團購美食  ◆86小舖◆",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Bs8qT11YWd1vbnk6hApYlg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p066244835790-item-3359xf3x0700x0700-m.jpg",
								"saleRank7": 14,
								"price": 299,
								"store": {
									"storeId": "86shops",
									"storeName": "86小舖"
								}
							}
						}]
					}, {
						"categoryName": "涼夏風扇熱銷榜",
						"storeRanks": [{
							"storeId": "tlw",
							"storeName": "特力屋"
						}, {
							"storeId": "02410515",
							"storeName": "皇兒小舖"
						}, {
							"storeId": "gold9999",
							"storeName": "最便宜之生活達人館"
						}, {
							"storeId": "sunspring",
							"storeName": "雅山家電百貨館"
						}, {
							"storeId": "allsale",
							"storeName": "All Sale電器共和國"
						}, {
							"storeId": "bearbowl",
							"storeName": "熊大碗福利社"
						}, {
							"storeId": "eclife",
							"storeName": "良興EcLife 購物網"
						}, {
							"storeId": "jas3c",
							"storeName": "中彰投電器百貨量販"
						}, {
							"storeId": "3bjj",
							"storeName": "三兄弟生活家電城"
						}, {
							"storeId": "asap888",
							"storeName": "ASAP 全球購"
						}, {
							"storeId": "longmei",
							"storeName": "隆美家電生活館"
						}, {
							"storeId": "hanshin",
							"storeName": "漢神百貨"
						}, {
							"storeId": "dodo_shoping",
							"storeName": "嘟嘟屋"
						}, {
							"storeId": "goodlife2011",
							"storeName": "nice家電館"
						}, {
							"storeId": "sfe_77",
							"storeName": "七級風線上購物"
						}, {
							"storeId": "amart",
							"storeName": "愛買線上購物"
						}, {
							"storeId": "e-kit",
							"storeName": "e-Kit 逸奇科技"
						}, {
							"storeId": "sean168",
							"storeName": "燈王的店"
						}, {
							"storeId": "hongyuang",
							"storeName": "宏遠國際物聯"
						}, {
							"storeId": "azmall",
							"storeName": "CH 翠亨生活館"
						}, {
							"storeId": "buy_here007",
							"storeName": "元元家電館"
						}, {
							"storeId": "kercherkao",
							"storeName": "可傑數位"
						}, {
							"storeId": "turnhow98",
							"storeName": "紐約周"
						}, {
							"storeId": "wonder173",
							"storeName": "心微笑購物"
						}, {
							"storeId": "wuming6688",
							"storeName": "無名商城"
						}, {
							"storeId": "netshop",
							"storeName": "3C大碗公"
						}],
						"productRanks": [{
							"rankStatus": "in",
							"product": {
								"productId": "p0647101665321",
								"productName": "【特力屋】聲寶 14吋微電腦遙控DC節能立扇-SK-FG14DR",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/yzdsPM0b3yajGD0Y568nfw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0647101665321-item-6635xf3x0370x0370-m.jpg",
								"saleRank7": 112,
								"price": 1688,
								"store": {
									"storeId": "tlw",
									"storeName": "特力屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p07802964743",
								"productName": "台灣製造‧安心保證《聲寶》14吋機械式立扇 SK-FC14",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/is_HM.WiNi7fweSnHGeUDA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p07802964743-item-0099xf3x0600x0600-m.jpg",
								"saleRank7": 57,
								"price": 649,
								"store": {
									"storeId": "gold9999",
									"storeName": "最便宜之生活達人館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0532101091036",
								"productName": "共田F95B 芭蕉扇【USB迷你充電風扇】降溫神器 超靜音 迷你風扇 創意生日禮物 團購有批發價 扇",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/1iY73q8MxPC1mBIuk4BJRQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0532101091036-item-1441xf3x0800x0600-m.jpg",
								"saleRank7": 23,
								"price": 163,
								"store": {
									"storeId": "02410515",
									"storeName": "皇兒小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0031123552909",
								"productName": "【樂司科LSK】AirEgg巨蛋・DC直流節能循環吸頂扇 14” LSK-1431",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/t56JyLxBRsobu3zYAa2PsQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0031123552909-item-4928xf3x0500x0500-m.jpg",
								"saleRank7": 21,
								"price": 2548,
								"store": {
									"storeId": "eclife",
									"storeName": "良興EcLife 購物網"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p09404674998",
								"productName": "涼夏搶殺優惠↘惠騰14吋節能立扇/涼風扇/電扇 (FR-14119)㊣榮獲MIT台灣製造微笑標章、節",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xyKZM2kFL5DwjP99gEh1JQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p09404674998-item-5520xf3x0600x0600-m.jpg",
								"saleRank7": 20,
								"price": 446,
								"store": {
									"storeId": "sunspring",
									"storeName": "雅山家電百貨館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p064780744075",
								"productName": "【特力屋】新笛16吋SD-1116",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/GR6upd37D9rlWq1aQiR16w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p064780744075-item-6466xf3x0370x0370-m.jpg",
								"saleRank7": 19,
								"price": 613,
								"store": {
									"storeId": "tlw",
									"storeName": "特力屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p07802964824",
								"productName": "台灣製造‧安心保證《聲寶》16吋機械式立扇 SK-FR16",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/V4UdZqUM0NlHtujG9PXVHQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p07802964824-item-9809xf3x0600x0600-m.jpg",
								"saleRank7": 19,
								"price": 849,
								"store": {
									"storeId": "gold9999",
									"storeName": "最便宜之生活達人館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p008083603588",
								"productName": "◤A級福利品‧數量有限◢ SAMPO 聲寶 負離子機械式定時大廈扇 SK-FG82T",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/A.egTupFFdqZzD7b1D6u8Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p008083603588-item-0583xf3x0500x0500-m.jpg",
								"saleRank7": 14,
								"price": 849,
								"store": {
									"storeId": "allsale",
									"storeName": "All Sale電器共和國"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0532108594304",
								"productName": "【共田正版暴風版 】共田芭蕉扇 正品 原廠 2016 F95B 暴風版 7W 電機 風力更強",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/afKqFWwEmxotQhXtsNDjOw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0532108594304-item-9075xf3x0741x0718-m.jpg",
								"saleRank7": 14,
								"price": 227,
								"store": {
									"storeId": "02410515",
									"storeName": "皇兒小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0145105916518",
								"productName": "『Panasonic』☆國際牌14吋DC變頻立扇F-L14DMD /FL14DMD **免運費**",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/cokMOw4tisfLiENXVpg9Hw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0145105916518-item-6671xf3x0600x0600-m.jpg",
								"saleRank7": 13,
								"price": 2648,
								"store": {
									"storeId": "3bjj",
									"storeName": "三兄弟生活家電城"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p008061398834",
								"productName": "◤A級福利出清品‧限量搶購中◢ SAMPO 聲寶 12吋 機械式定時立扇 SK-FH12T",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/JMvkRqf16jwGbp8AcBt5.A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p008061398834-item-0158xf3x0318x0600-m.jpg",
								"saleRank7": 10,
								"price": 628,
								"store": {
									"storeId": "allsale",
									"storeName": "All Sale電器共和國"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0629101612140",
								"productName": "(福利品) KFC-MN925-G【Kolin歌林】馬卡龍９吋循環扇(薄荷綠) 保固免運-隆美家電",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/zBNKPtSbtULIWAAtn5234Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0629101612140-item-0470xf3x0600x0600-m.jpg",
								"saleRank7": 10,
								"price": 199,
								"store": {
									"storeId": "longmei",
									"storeName": "隆美家電生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0363129035653",
								"productName": "風扇 超靜音無葉風扇 無扇葉電風扇 110V 現貨",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ingxyDLh4ysZ1zMyEJKKew--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0363129035653-item-3368xf3x0600x0600-m.jpg",
								"saleRank7": 9,
								"price": 1849,
								"store": {
									"storeId": "turnhow98",
									"storeName": "紐約周"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0532101677385",
								"productName": "2016新發明設計 途訊 K068 無線藍芽 麥克風 K歌 麥克風喇叭 隨身KTV 天籟K歌 隨身唱 藍芽麥克風",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/A9XD635ZgSNAU556zj5btQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0532101677385-item-5067xf3x0402x0401-m.jpg",
								"saleRank7": 9,
								"price": 170,
								"store": {
									"storeId": "02410515",
									"storeName": "皇兒小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0647130170658",
								"productName": "歌林16吋遙控DC扇電風扇KF-A1601DC",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/EEMRi8ToX.wNgNNlCrXrxA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0647130170658-item-8989xf3x0370x0370-m.jpg",
								"saleRank7": 9,
								"price": 1780,
								"store": {
									"storeId": "tlw",
									"storeName": "特力屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0145108852366",
								"productName": "SANYO 三洋 14吋DC變頻遙控電扇 EF-14DRA /EF14DRA **免運費**",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/1G39YIyTUyb6nX7umbtSBg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0145108852366-item-9855xf3x0600x0600-m.jpg",
								"saleRank7": 8,
								"price": 1290,
								"store": {
									"storeId": "3bjj",
									"storeName": "三兄弟生活家電城"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0677109809551",
								"productName": "『無名』 夾式 2200mAh 迷你 USB 風扇 外出 口袋 充電式 可夾 小電扇 小風扇 電風扇 居家 辦公室 K07106",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/1At4JTu2t0RgEElWi7u1GQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0677109809551-item-4654xf3x0600x0600-m.jpg",
								"saleRank7": 8,
								"price": 269,
								"store": {
									"storeId": "wuming6688",
									"storeName": "無名商城"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0046128865442",
								"productName": "Panasonic 國際牌 F-H16EXD-K 16吋 DC直流 遙控立扇 電風扇【公司貨】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/FbcWjnUHbiVpkvAzbtyvWA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0046128865442-item-9134xf3x0500x0500-m.jpg",
								"saleRank7": 7,
								"price": 5148,
								"store": {
									"storeId": "cheapnet",
									"storeName": "奇博網"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p006180191984",
								"productName": "【燈王】台灣製 36吋 / 42吋 / 52吋 吊扇 (附遙控器) ☆ 白色 SC353-RC",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/QW1mysKdJfqkEJgs5ah6nA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p006180191984-item-1091xf3x0539x0300-m.jpg",
								"saleRank7": 7,
								"price": 1650,
								"store": {
									"storeId": "sean168",
									"storeName": "燈王的店"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p008059222392",
								"productName": "SAMPO 聲寶 12吋DC節能微電腦遙控立扇 SK-AC1212",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/N5lyZdMgFKz6k240S9Bo5Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p008059222392-item-3905xf3x0500x0500-m.jpg",
								"saleRank7": 7,
								"price": 1150,
								"store": {
									"storeId": "allsale",
									"storeName": "All Sale電器共和國"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0532130110903",
								"productName": "雪花牌夾式風扇 送鋰電池 360°旋轉 夾子 充電 USB風扇無級變速 靜音電扇  嬰兒車迷你電風扇",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/YkkVMbE9E9hdcK.tWLTGZA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0532130110903-item-9372xf3x0758x0685-m.jpg",
								"saleRank7": 7,
								"price": 254,
								"store": {
									"storeId": "02410515",
									"storeName": "皇兒小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0586130086210",
								"productName": "4吋USB充電小風扇 嬰兒車夾 迷你風扇 可夾便攜",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Pnuw.jAF9rxnfoMqA2LAjg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0586130086210-item-5481xf3x0500x0500-m.jpg",
								"saleRank7": 7,
								"price": 264,
								"store": {
									"storeId": "mamamiya",
									"storeName": "米妮希望屋 (Mini Wish)"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p073287581958",
								"productName": "德律風根 16吋 DC直流變頻電風扇 TF-16DC",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/SVxTME51YgoZQUbNpIRk8w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p073287581958-item-4666xf3x0350x0350-m.jpg",
								"saleRank7": 7,
								"price": 1640,
								"store": {
									"storeId": "yk01",
									"storeName": "雅光電器商城"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p094038716253",
								"productName": "涼夏搶殺優惠↘惠騰14吋節能立扇/涼風扇/電扇 (FR-14119)㊣榮獲MIT台灣製造微笑標章、節能標章",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/avrMt3QBpTKWKZPofZESSA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p094038716253-item-4950xf3x1000x1000-m.jpg",
								"saleRank7": 7,
								"price": 474,
								"store": {
									"storeId": "sunspring",
									"storeName": "雅山家電百貨館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0145103873415",
								"productName": "SAMPO聲寶 16吋ECO智能溫控DC節能風扇 SK-FG16DR/SKFG16DR **免運費**",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/gwMXhUQnrrnCzprUAwOBRw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0145103873415-item-9885xf3x0500x0500-m.jpg",
								"saleRank7": 6,
								"price": 1690,
								"store": {
									"storeId": "3bjj",
									"storeName": "三兄弟生活家電城"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p014572721409",
								"productName": "Panasonic國際牌16吋DC變頻立扇 F-H16CND /FH16CND **免運費**",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/3TL9jb60YqQ_Jym9ZZUwew--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p014572721409-item-2987xf3x0500x0475-m.jpg",
								"saleRank7": 6,
								"price": 3470,
								"store": {
									"storeId": "3bjj",
									"storeName": "三兄弟生活家電城"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0174104379667",
								"productName": "【艾來家電】現貨免等 台灣通用G.MUST 10吋新型360度立體擺頭電扇/工業扇/桌扇 GM-1037",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/MgEgJCLUqVvHMA8tpF7cvA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0174104379667-item-1255xf3x0400x0400-m.jpg",
								"saleRank7": 6,
								"price": 490,
								"store": {
									"storeId": "vivian625788",
									"storeName": "艾來家電生活屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0465130456880",
								"productName": "【SAMPO 聲寶】16吋微電腦遙控DC馬達立扇 SK-FK16DR",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/3zI4VW8Xd5SraUQqJQnk1A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0465130456880-item-6614xf3x0500x0500-m.jpg",
								"saleRank7": 6,
								"price": 1809,
								"store": {
									"storeId": "sfe_77",
									"storeName": "七級風線上購物"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0532101656902",
								"productName": "超低價 大車輪鐵棒君 體操單槓遊戲 體操玩具 體操機 桌上遊戲 桌遊 小心惡犬 家有惡犬 砸派機",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/X_p2vgsq6ie8Q_E8wIp_mg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0532101656902-item-7835xf3x0627x0627-m.jpg",
								"saleRank7": 6,
								"price": 163,
								"store": {
									"storeId": "02410515",
									"storeName": "皇兒小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p07903555260",
								"productName": "【中彰投電器】華冠(18吋)鋁葉工業升降立扇，FT-189【全館刷卡分期+免運費】台灣精品，三段風速",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/nzoCVOl.QUq_fpeHNJ.hzA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p07903555260-item-5237xf3x0476x0800-m.jpg",
								"saleRank7": 6,
								"price": 690,
								"store": {
									"storeId": "jas3c",
									"storeName": "中彰投電器百貨量販"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p090278728685",
								"productName": "大同大廈扇TF-HE08 遙控電扇 大同電扇 大同立扇 冷氣房電扇 宗霖",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/jtVxXNJWX7u3OKhfoDE_6Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p090278728685-item-0809xf3x0350x0350-m.jpg",
								"saleRank7": 6,
								"price": 2880,
								"store": {
									"storeId": "jap563567",
									"storeName": "宗霖電器行"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p094013775949",
								"productName": "▍涼夏輕巧型 ▍ 惠騰10吋桌扇/立扇/涼風扇/電扇(FR-101)㊣榮獲台灣MIT標章認證 **宅",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/6YCaYAVy37t1dkaQkVu8NA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p094013775949-item-9033xf3x1000x1000-m.jpg",
								"saleRank7": 6,
								"price": 436,
								"store": {
									"storeId": "sunspring",
									"storeName": "雅山家電百貨館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0990108050697",
								"productName": "可傑  愛迪生  EDISON  EDS-B208  大風量USB電風扇  可夾式  風力強  附掛繩.支架   涼夏熱消!",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/H10opOOwlmW5r2Y7YVd6Iw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0990108050697-item-0029xf3x0600x0600-m.jpg",
								"saleRank7": 6,
								"price": 280,
								"store": {
									"storeId": "kercherkao",
									"storeName": "可傑數位"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0031128422949",
								"productName": "★台灣製★ 良將【14吋】強化鋼管立地扇 (LJ-141)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/hJ5GJE9SpSWoWikqrkMktA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0031128422949-item-0906xf3x0300x0300-m.jpg",
								"saleRank7": 5,
								"price": 941,
								"store": {
									"storeId": "eclife",
									"storeName": "良興EcLife 購物網"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p005933455521",
								"productName": "好買家＊清涼一夏★ yaya 樹藤 造型風扇/USB風扇/USB孔供電/低噪音設計/USB插頭/電腦散熱",
								"largeMainImageUrl": "",
								"saleRank7": 5,
								"price": 0,
								"store": {
									"storeId": "gbh",
									"storeName": "好買家"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p008030907392",
								"productName": "100%台灣製造 SANTORY 山多力 16吋立地電扇 SL-168B **可刷卡!免運費**",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/TQYHqIuFGCo2i.GDD_qbGQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p008030907392-item-7396xf3x0600x0600-m.jpg",
								"saleRank7": 5,
								"price": 640,
								"store": {
									"storeId": "allsale",
									"storeName": "All Sale電器共和國"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p008073406599",
								"productName": "◤台灣製造◢ 華冠牌 14吋 掛壁扇 / 吊扇 / 涼風扇 / 電扇 BT-1456 **可刷卡!免運費**",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/4tepW1e9nieWV3VQqe6I7Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p008073406599-item-0239xf3x0500x0500-m.jpg",
								"saleRank7": 5,
								"price": 466,
								"store": {
									"storeId": "allsale",
									"storeName": "All Sale電器共和國"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p033554853990",
								"productName": "台灣通用G.MUST 14吋新型360度立體擺頭電扇 GM-1436 【刷卡分期+免運】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/e7dJILE2N.5vWJ_a9RKswA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033554853990-item-4438xf3x0600x0600-m.jpg",
								"saleRank7": 5,
								"price": 788,
								"store": {
									"storeId": "goodlife2011",
									"storeName": "nice家電館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0532100761156",
								"productName": "360°旋轉 夾子 充電 USB風扇無級變速 靜音電扇 18650鋰電池 嬰兒車迷你電風扇　扇　推車　狗　嬰兒",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/b7DqcdBRDXseb0DNlTdUwg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0532100761156-item-6835xf3x0868x0752-m.jpg",
								"saleRank7": 5,
								"price": 254,
								"store": {
									"storeId": "02410515",
									"storeName": "皇兒小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0595103712324",
								"productName": "THOMSON湯姆盛 微電腦水冷箱扇 SA-F03【福利品】",
								"largeMainImageUrl": "",
								"saleRank7": 5,
								"price": 0,
								"store": {
									"storeId": "wonder173",
									"storeName": "心微笑購物"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p064793422601",
								"productName": "【特力屋】S&D新笛16吋DC直流遙控壁扇SD-1531RD",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/DOWbwoRDko4_bREUBY2wcg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p064793422601-item-3805xf3x0370x0370-m.jpg",
								"saleRank7": 5,
								"price": 1650,
								"store": {
									"storeId": "tlw",
									"storeName": "特力屋"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0703105869575",
								"productName": "【創駿】華 手持式 折疊 迷你 外出風扇 電風扇 隨身扇 陪考扇 充電電池 支架風扇",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/nsXyrBZCCpcJdOwBPxoZWA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0703105869575-item-1362xf3x0750x0589-m.jpg",
								"saleRank7": 5,
								"price": 125,
								"store": {
									"storeId": "otakeshop",
									"storeName": "創駿"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p07901658697",
								"productName": "【中彰投電器】華冠牌(16吋)高級立扇,BT-1690 【全館刷卡分期+免運費】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/cBj6IkhxOKCY6cOmL_CRhw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p07901658697-item-7090xf3x0250x0250-m.jpg",
								"saleRank7": 5,
								"price": 638,
								"store": {
									"storeId": "jas3c",
									"storeName": "中彰投電器百貨量販"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p079078305376",
								"productName": "【中彰投電器】台灣通用(16吋)壁掛扇，GM-1601【全館刷卡分期+免運費】以庫存顏色為主~",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/JsbzTkQ17Cu7EbKZKrnKIg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p079078305376-item-5684xf3x0478x0480-m.jpg",
								"saleRank7": 5,
								"price": 610,
								"store": {
									"storeId": "jas3c",
									"storeName": "中彰投電器百貨量販"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p088078114448",
								"productName": "【涼風精靈】小風扇 攜帶式 可充電 LED燈 USB充電 18650充電可攜式三段超強力小風扇 YUKAI",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/_kNd4xJZELnMjVl4u9C6jg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p088078114448-item-4301xf3x0503x0541-m.jpg",
								"saleRank7": 5,
								"price": 105,
								"store": {
									"storeId": "yukai",
									"storeName": "耍新機"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p094013566153",
								"productName": "↘↘強風下殺↘↘惠騰10吋鋁葉工業扇/桌扇/立扇/電扇(FR-108)㊣台灣製造 品質有保障",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ar.wEamgIRkWUmEzixmu6w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p094013566153-item-4769xf3x0650x0500-m.jpg",
								"saleRank7": 5,
								"price": 446,
								"store": {
									"storeId": "sunspring",
									"storeName": "雅山家電百貨館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0330103147312",
								"productName": "白蘭氏紅膠原青春飲14入【屈臣氏】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/67LB8eVgrh5uy5THrmem2A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0330103147312-item-4963xf3x0600x0600-m.jpg",
								"saleRank7": 18,
								"price": 936,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p033230761617",
								"productName": "《第二件5折》華齊堂K-1頂級奈米珍珠粉膠囊(120粒/瓶)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/8sSEw.gEZqXKfpHBG9pz9w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033230761617-item-1027xf3x0490x0498-m.jpg",
								"saleRank7": 18,
								"price": 1037,
								"store": {
									"storeId": "justcome",
									"storeName": "家適康生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p024684728398",
								"productName": "fitizen 有酵習慣 1包 (117粒)   【聚美小舖】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ab8WiU9hJQVbKfICmDcpEQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p024684728398-item-9397xf3x0600x0600-m.jpg",
								"saleRank7": 17,
								"price": 485,
								"store": {
									"storeId": "gily",
									"storeName": "聚美小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p033010020625",
								"productName": "【屈臣氏】白蘭氏 五味子芝麻素_120粒",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/OZaI.FeOCPkJs6dB8Iu1Yw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033010020625-item-0752xf3x0650x0386-m.jpg",
								"saleRank7": 17,
								"price": 630,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0700103533844",
								"productName": "買3送1~自然革命 安敏樂 限量組【新高橋藥妝】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/_weBh_2AlHm4zFo2l6YwNg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0700103533844-item-5337xf3x0500x0500-m.jpg",
								"saleRank7": 17,
								"price": 4470,
								"store": {
									"storeId": "bg_drug",
									"storeName": "新高橋藥妝"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0051128767200",
								"productName": "奇亞籽 500G大包裝  鼠尾草籽 CHIA SEED 奇異子【菓青市集】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/FvJXxM1_02foINKfdFOSYA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0051128767200-item-8210xf3x0640x0640-m.jpg",
								"saleRank7": 17,
								"price": 249,
								"store": {
									"storeId": "greenmarket",
									"storeName": "菓青市集GreenMarket"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p033040242124",
								"productName": "DHC 綜合維他命 (30日份)【屈臣氏】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/YHAPfaSB.yIPi8D60.Eyow--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p033040242124-item-3469xf3x0600x0600-m.jpg",
								"saleRank7": 17,
								"price": 221,
								"store": {
									"storeId": "watsons",
									"storeName": "屈臣氏Watsons"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p035858802428",
								"productName": "新品限時超殺-《懶人夜間美體法》多重胺基酸膠囊 (60顆/瓶) (約1個月份)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/C0YgGVBxFaw4aS7NUkrNSQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p035858802428-item-8851xf3x0500x0500-m.jpg",
								"saleRank7": 16,
								"price": 279,
								"store": {
									"storeId": "oimmortal",
									"storeName": "歐瑞納美保健生活館"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0368113693226",
								"productName": "【即期良品 】紅薑黃先生 100顆/瓶",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/kDOQCVk2D3CYmlsO9N4tDQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0368113693226-item-2772xf3x0800x0800-m.jpg",
								"saleRank7": 16,
								"price": 500,
								"store": {
									"storeId": "babyoushop",
									"storeName": "babyou姊妹淘"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0088130823896",
								"productName": "【iVENOR】獨家日本專利二代強效塑崩錠60錠 效期2019【淨妍美肌】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/UdiP7dtoh98nre6EvwaSzA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0088130823896-item-3774xf3x0450x0463-m.jpg",
								"saleRank7": 15,
								"price": 555,
								"store": {
									"storeId": "ap",
									"storeName": "淨妍美肌"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p048683956432",
								"productName": "SUNTORY 三得利 Milcolla 次世代蜜露珂娜 膠原蛋白(30包盒裝)【小三美日】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/dtWrdOzhx.LtoNwgFK_MjA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048683956432-item-0013xf3x0600x0600-m.jpg",
								"saleRank7": 15,
								"price": 1690,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p066244835790",
								"productName": "易珈生技 纖Q好手藝 紅豆水/綠豆水/薏仁水 30天份 沖泡飲品/團購美食  ◆86小舖◆",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Bs8qT11YWd1vbnk6hApYlg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p066244835790-item-3359xf3x0700x0700-m.jpg",
								"saleRank7": 14,
								"price": 299,
								"store": {
									"storeId": "86shops",
									"storeName": "86小舖"
								}
							}
						}]
					}, {
						"categoryName": "行動電源熱銷榜",
						"storeRanks": [{
							"storeId": "diff",
							"storeName": "DIFF"
						}, {
							"storeId": "1234567",
							"storeName": "AgoG"
						}, {
							"storeId": "hungstore",
							"storeName": "HUNG"
						}, {
							"storeId": "runway",
							"storeName": "Runway Collection"
						}, {
							"storeId": "honlin",
							"storeName": "浤林電腦"
						}, {
							"storeId": "hongyuang",
							"storeName": "宏遠國際物聯"
						}, {
							"storeId": "sexyup",
							"storeName": "Sexy up"
						}, {
							"storeId": "airraid",
							"storeName": "ishop 鑽飾界"
						}, {
							"storeId": "wearmall",
							"storeName": "葳爾洋行購物網wear"
						}, {
							"storeId": "kenny77815",
							"storeName": "JYstore 京育小舖"
						}, {
							"storeId": "conishop",
							"storeName": "coni shop"
						}, {
							"storeId": "goshop",
							"storeName": "GOSHOP"
						}, {
							"storeId": "wini",
							"storeName": "WiNi唯你所選"
						}, {
							"storeId": "unicornforu",
							"storeName": "Unicorn 手機殼"
						}, {
							"storeId": "3cdada",
							"storeName": "3C達人通"
						}, {
							"storeId": "shi_dah",
							"storeName": "Damn Richer"
						}, {
							"storeId": "img20000",
							"storeName": "極品e世代"
						}, {
							"storeId": "yukai",
							"storeName": "耍新機"
						}, {
							"storeId": "3c-phone",
							"storeName": "一手流通3C"
						}, {
							"storeId": "12345",
							"storeName": "OneTwo水Phone"
						}, {
							"storeId": "dashop",
							"storeName": "DA量販店"
						}, {
							"storeId": "loveshop",
							"storeName": "Love Shop批發小舖"
						}, {
							"storeId": "appletree88",
							"storeName": "蘋果樹日韓配件"
						}, {
							"storeId": "ben",
							"storeName": "3C共和國"
						}, {
							"storeId": "arz",
							"storeName": "ARZ宇勝通訊"
						}, {
							"storeId": "hungmo",
							"storeName": "糖心牛仔"
						}],
						"productRanks": [{
							"rankStatus": "in",
							"product": {
								"productId": "p0309111902485",
								"productName": "【台中平價鋪】全新 ASUS ZenPower Combo 10050 雙USB快充行動電源  (10050mAh)  (銀色)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/06PDQJq64ctVGkUgYL1Jug--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0309111902485-item-4692xf3x0400x0400-m.jpg",
								"saleRank7": 46,
								"price": 999,
								"store": {
									"storeId": "honlin",
									"storeName": "浤林電腦"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p059679453926",
								"productName": "(9527嚴選)迷你芭蕉扇可充電便攜式手持小型風扇手拿學生宿舍蓄電池小風扇",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/jaFVvIGKDKt2PZiCVHbe0g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p059679453926-item-8667xf3x0600x0600-m.jpg",
								"saleRank7": 29,
								"price": 174,
								"store": {
									"storeId": "hongyuang",
									"storeName": "宏遠國際物聯"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0005119491114",
								"productName": "手機充電支架 平板 懶人支架 座充 移動 便攜式支架 變形金剛懶人支架行動電源",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/GHejl8UYIYpC9YLQo66dFw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0005119491114-item-2722xf3x0600x0600-m.jpg",
								"saleRank7": 27,
								"price": 499,
								"store": {
									"storeId": "runway",
									"storeName": "Runway Collection"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0100124755209",
								"productName": "小米行動電源 20000mah 原廠正品 防偽標籤 現貨供應  輸出3.6A 中國小米官方購買 絕對正版",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/GXoCforcj9WZsCY.PYQm5Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0100124755209-item-3399xf3x1024x1024-m.jpg",
								"saleRank7": 25,
								"price": 745,
								"store": {
									"storeId": "airraid",
									"storeName": "ishop 鑽飾界"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0648109853970",
								"productName": "✔原廠正品 小米行動電源10000mah行動電源",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/5x3mewOpDcJeLbscUujz7A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0648109853970-item-4194xf3x0750x0751-m.jpg",
								"saleRank7": 24,
								"price": 495,
								"store": {
									"storeId": "1234567",
									"storeName": "AgoG"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p029181278475",
								"productName": "超越50000mah 正品超薄馬卡龍行動電源 買1送15贈品 移動電源 隨身電源 實標8000mah 支援小米",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/GlLnQfErUHSE8ONEDJNTHA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p029181278475-item-2597xf3x0600x0600-m.jpg",
								"saleRank7": 19,
								"price": 366,
								"store": {
									"storeId": "diff",
									"storeName": "DIFF"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0339121419427",
								"productName": "【PB】iPhone7背夾電池10000mAh行動電源iPhone 7 plus手機殼 後蓋 無線充電器 支架iPhone 6 6S iPhone 6s plus",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/oanB.iLpi6aM2J0iTs8BGw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0339121419427-item-4709xf3x0750x0750-m.jpg",
								"saleRank7": 18,
								"price": 396,
								"store": {
									"storeId": "hungstore",
									"storeName": "HUNG"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0648112226069",
								"productName": "全新原廠小米行動電源20000mah 各廠牌皆適用 HTC10 HTC One HTC Desire HTC Butterfly M9 M8 E9 E8 S9 max",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/6a75Tg2na3QbWHdonNlhSA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0648112226069-item-1899xf3x0750x0751-m.jpg",
								"saleRank7": 17,
								"price": 899,
								"store": {
									"storeId": "1234567",
									"storeName": "AgoG"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p029181802187",
								"productName": "超越50000mah大容量 棉花糖行動電源 買1送15贈品 千萬產品責任險 移動電源 HL-10400型 支援小米",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/EKOruvNe746LtfLBnBAwMA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p029181802187-item-8412xf3x0600x0600-m.jpg",
								"saleRank7": 16,
								"price": 366,
								"store": {
									"storeId": "diff",
									"storeName": "DIFF"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p029185696478",
								"productName": "正品【超越60000mah】行動電源 超薄鋁合金剛 買1送15贈品 移動電源 充電器 隨身電源 認證 實標8000mah",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/1RiCipgPTlpXAFEvzDGMbQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p029185696478-item-2692xf3x0600x0600-m.jpg",
								"saleRank7": 15,
								"price": 366,
								"store": {
									"storeId": "diff",
									"storeName": "DIFF"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0005127526865",
								"productName": "超薄背夾 金色邊框 iPhone 7 plus I7 蘋果 全包手機殼 行動背夾式 保護殼",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/tmulb3PtTSk8DIATLiIkog--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0005127526865-item-3303xf3x0600x0600-m.jpg",
								"saleRank7": 12,
								"price": 699,
								"store": {
									"storeId": "runway",
									"storeName": "Runway Collection"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0339125524613",
								"productName": "【PB】水晶藍牙音箱手機低音炮插卡發光七彩燈迷妳無線小裂紋小音響",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/bBk0rEAkzTNLvl_kTLgOtA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0339125524613-item-3603xf3x0800x0800-m.jpg",
								"saleRank7": 12,
								"price": 165,
								"store": {
									"storeId": "hungstore",
									"storeName": "HUNG"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0119116021580",
								"productName": "IPHONE7 升級版 背夾式行動電源   與IPHONE6通用  原廠晶片 大容量 10000mAh 現貨 [ WiNi ]",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/aFmbCcjw10zXJWlYtEV5TA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0119116021580-item-3790xf3x0750x0750-m.jpg",
								"saleRank7": 11,
								"price": 404,
								"store": {
									"storeId": "wini",
									"storeName": "WiNi唯你所選"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0290121024633",
								"productName": "ASUS ZenPower 原廠行動電源 (10050) 掌中王 移動電源",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/YOSFjXlOtP6YfG0IsiUd9g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0290121024633-item-7200xf3x0760x0651-m.jpg",
								"saleRank7": 11,
								"price": 524,
								"store": {
									"storeId": "3c-phone",
									"storeName": "一手流通3C"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p029168166986",
								"productName": "《DIFF》檢驗合格 超越虛標20000mah行動電源 買1送15贈品 移動電源 實標11250mah 支援小米",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/VoKrhvpx3xEeOgSxyQ_s7Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p029168166986-item-7550xf3x0600x0600-m.jpg",
								"saleRank7": 11,
								"price": 336,
								"store": {
									"storeId": "diff",
									"storeName": "DIFF"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p029178348378",
								"productName": "《DIFF》韓國摔不破汽水瓶 隨身杯 水瓶 水杯 霧面水壺 550ml My Bottle 隨身瓶 環保材質 隨行杯",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/l4u0Uya1OAU7b5FaXHBMNA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p029178348378-item-2538xf3x0600x0600-m.jpg",
								"saleRank7": 11,
								"price": 366,
								"store": {
									"storeId": "diff",
									"storeName": "DIFF"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p037388198166",
								"productName": "【極品e世代】【小米原廠】小米行動電源10000mAh iPhone6 小米note note4 m8 820行動電源",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/08QYUUqTBwVWFHxl5HKudg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p037388198166-item-3250xf3x0600x0600-m.jpg",
								"saleRank7": 11,
								"price": 365,
								"store": {
									"storeId": "img20000",
									"storeName": "極品e世代"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0522124576332",
								"productName": "Damn Richer▲現貨下殺超低價Hello kitty多拉A夢行動電源禮盒(數量有限)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/VJ7SoIasdyhG4Mr_fSmS4A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0522124576332-item-5289xf3x0700x0466-m.jpg",
								"saleRank7": 11,
								"price": 199,
								"store": {
									"storeId": "shi_dah",
									"storeName": "Damn Richer"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0702100611867",
								"productName": "小米 行動電源 金色 紅色 台灣公司貨 10000mAh 移動電源 iPhone 6s 6 Plus Note5 A9 Z5 j7",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Jg3z.olBOrTHeQrtSjMDtg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0702100611867-item-4433xf3x0500x0500-m.jpg",
								"saleRank7": 11,
								"price": 545,
								"store": {
									"storeId": "kenny77815",
									"storeName": "JYstore 京育小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0648109510411",
								"productName": "✔臺灣原廠小米行動電源10000mah 各廠牌皆適用 ASUS ZenFone2 PadFone Fonepad ZenWatch Zen Power ZenPad8.0",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/k59ITMicOuwvEH4_jFmhFw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0648109510411-item-7565xf3x0750x0751-m.jpg",
								"saleRank7": 10,
								"price": 495,
								"store": {
									"storeId": "1234567",
									"storeName": "AgoG"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p064897280076",
								"productName": "✔臺灣原廠保固✔免運費✔結帳再打85折✔立即出貨✔贈送保護套 全新小米行動電源10000mah銀色",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/OnpSk4HOjiQ_S_OMgjbHzw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p064897280076-item-0291xf3x0750x0751-m.jpg",
								"saleRank7": 10,
								"price": 495,
								"store": {
									"storeId": "1234567",
									"storeName": "AgoG"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0702114145383",
								"productName": "小米 行動電源 公司貨 10000mAh 高配版 移動電源 iPhone 6s 6 Plus 精靈寶可夢 行動電源 JY",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/RyXewbqIMFe0bRmgeehFYw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0702114145383-item-9352xf3x0500x0500-m.jpg",
								"saleRank7": 9,
								"price": 790,
								"store": {
									"storeId": "kenny77815",
									"storeName": "JYstore 京育小舖"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p018749709956",
								"productName": "【火紅限量】小米原廠行動電源 10400mAh 【小米公司貨】MI2 小米2 2S 紅米機 小米3代 MI3",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/t.xEDafTx_u_iLDw86AsXA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p018749709956-item-5189xf3x0600x0571-m.jpg",
								"saleRank7": 8,
								"price": 499,
								"store": {
									"storeId": "wearmall",
									"storeName": "葳爾洋行購物網wear"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p029154888901",
								"productName": "行動電源20000 mah 送全套配件 移動電源 隨身電源 台灣製造 有千萬產險 支援:ZenFone6.SONY Z",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/93nen7uFShIKd9R.BxWwOA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p029154888901-item-5048xf3x0600x0600-m.jpg",
								"saleRank7": 8,
								"price": 366,
								"store": {
									"storeId": "diff",
									"storeName": "DIFF"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p029178296270",
								"productName": "背心.小可愛【DIFF】女裝韓版棉質背心 螺紋工字 舒適彈力 四季百搭 內搭",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ZQtYLbp_M0Yvol1aIu9NmA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p029178296270-item-6524xf3x0600x0600-m.jpg",
								"saleRank7": 8,
								"price": 366,
								"store": {
									"storeId": "diff",
									"storeName": "DIFF"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0537117489645",
								"productName": "【GOSHOP】原廠 公司貨 小米 行動電源2 10000 mah 2代 金色 保護套 快充 移動電源 2A",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/e_a4iVC.wlLipDvkl0e42Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0537117489645-item-2929xf3x1000x1000-m.jpg",
								"saleRank7": 8,
								"price": 530,
								"store": {
									"storeId": "goshop",
									"storeName": "GOSHOP"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0596116901170",
								"productName": "12000毫安超薄鋁合金移動電源 金剛俠超薄充電寶",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/8ZCkMD8xqhWqphMXmew5ZQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0596116901170-item-3176xf3x0746x0747-m.jpg",
								"saleRank7": 8,
								"price": 229,
								"store": {
									"storeId": "hongyuang",
									"storeName": "宏遠國際物聯"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0596116905951",
								"productName": "甜點棉花糖正品大容量移動電源12000毫安手機可愛充電寶通用迷你",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/rpjOyWt7hjO7aqbZI8wkgQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0596116905951-item-6376xf3x0621x0415-m.jpg",
								"saleRank7": 8,
								"price": 229,
								"store": {
									"storeId": "hongyuang",
									"storeName": "宏遠國際物聯"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0036126665707",
								"productName": "【coni shop】大容量20000mah超薄鋁合金聚合物行動電源 雙USB孔2.1A和1A適用所有手機和平板",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/OE.7.boyLhg5xypRtVLC6w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0036126665707-item-0744xf3x0600x0450-m.jpg",
								"saleRank7": 7,
								"price": 280,
								"store": {
									"storeId": "conishop",
									"storeName": "coni shop"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0188124277861",
								"productName": "Unicorn手機殼♥泡泡先生行動電源【AS10509003】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/K8AJzPUjHdwFr3JWNS3OMA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0188124277861-item-6420xf3x0600x0600-m.jpg",
								"saleRank7": 7,
								"price": 550,
								"store": {
									"storeId": "unicornforu",
									"storeName": "Unicorn 手機殼"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0291112686834",
								"productName": "正品【超越60000mah】超薄糖果色 行動電源 買1送15贈品 移動電源 充電器 隨身電源 認證 實標8000mah",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/a3GcFtw5q2CenO5Tb_3hbg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0291112686834-item-8812xf3x0600x0600-m.jpg",
								"saleRank7": 7,
								"price": 316,
								"store": {
									"storeId": "diff",
									"storeName": "DIFF"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0291128100494",
								"productName": "LIEQI LQ-035 補光鏡頭 三合一廣角鏡頭 直播必備 自拍神器 廣角鏡頭 補光廣角 補光鏡頭",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/iKZi7d3Q97.NN0bQ4ekdyw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0291128100494-item-7774xf3x0600x0600-m.jpg",
								"saleRank7": 7,
								"price": 366,
								"store": {
									"storeId": "diff",
									"storeName": "DIFF"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p039185534096",
								"productName": "Hello kitty手環鑲鑽行動電源12000mAh",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/QDIt75xSyf_TEFMIX7aaqw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p039185534096-item-1934xf3x0310x0308-m.jpg",
								"saleRank7": 7,
								"price": 590,
								"store": {
									"storeId": "sexyup",
									"storeName": "Sexy up"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0648110049448",
								"productName": "✔原廠小米行動電源10000mah 三色 各廠牌皆適用 SAMSUNG 三星 Galaxy Note S6 S7 edge A5 A7 A8 J3 J5 J7 Tab Gear",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ayop84H6yc5aP6gcwSdtYw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0648110049448-item-5472xf3x0750x0751-m.jpg",
								"saleRank7": 7,
								"price": 495,
								"store": {
									"storeId": "1234567",
									"storeName": "AgoG"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0648123085808",
								"productName": "小米行動電源10000高配版 原廠正品盒裝 神奇寶貝 iPhone7 移動電源 各廠牌手機皆適用 快速充電",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/H7c99NqY2oslNFtl2A3g5g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0648123085808-item-6638xf3x0750x0750-m.jpg",
								"saleRank7": 7,
								"price": 795,
								"store": {
									"storeId": "1234567",
									"storeName": "AgoG"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0005118214253",
								"productName": "10000mAh 背夾電池 iPhone 7 plus I6/I7通用款 蘋果 隱藏支架 超薄充電 手機殼 6s plus",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/cthg.UqIqR9v1FfJwjZA_Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0005118214253-item-3090xf3x0600x0600-m.jpg",
								"saleRank7": 6,
								"price": 499,
								"store": {
									"storeId": "runway",
									"storeName": "Runway Collection"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0005121024437",
								"productName": "無下巴 型號通用 iPhone 7 plus I6/I7通用款 蘋果 隱藏支架 超薄 手機殼 6s plus",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Cc7.GK_XIQOTdGdV9hQ8Tg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0005121024437-item-1091xf3x0600x0600-m.jpg",
								"saleRank7": 6,
								"price": 499,
								"store": {
									"storeId": "runway",
									"storeName": "Runway Collection"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0095126618374",
								"productName": "懶人支架手機支架 手機架 行動電源 多功能移動電源 10400毫安 變形金鋼 移動電源 充電寶【RS562】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/r9QpYTSMyyJz5dD8t3Za.w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0095126618374-item-0488xf3x0742x0742-m.jpg",
								"saleRank7": 6,
								"price": 539,
								"store": {
									"storeId": "life365",
									"storeName": "Life365"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0119127798846",
								"productName": "10400mAh  百變金剛 手機支架 行動電源 可折疊 手機支架 行動電源 雙USB輸出 大容量 看韓劇  [ WiNi ]",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/w_4sFICVjXtlarB3ghdQow--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0119127798846-item-1151xf3x0750x0750-m.jpg",
								"saleRank7": 6,
								"price": 442,
								"store": {
									"storeId": "wini",
									"storeName": "WiNi唯你所選"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p018793799263",
								"productName": "ASUS 華碩 ZenPower 10050 原廠行動電源 Z5 Z3 A9 M8 E9+ NOTE3 NOTE5 G3 G4 iPhone6 NOTE4 iPad S6 Edge J7",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/o8jejj1RA1VnyTU8MnMIMQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p018793799263-item-4649xf3x0600x0571-m.jpg",
								"saleRank7": 6,
								"price": 570,
								"store": {
									"storeId": "wearmall",
									"storeName": "葳爾洋行購物網wear"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0188128534081",
								"productName": "10000mAh 韓系 純白大理石 雙USB 行動電源 隨身電源 移動電源(附質感深灰不織布收納袋) 【AS10603028】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/oKjwdxPEuimAQRzmY3mBjg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0188128534081-item-3787xf3x0600x0600-m.jpg",
								"saleRank7": 6,
								"price": 550,
								"store": {
									"storeId": "unicornforu",
									"storeName": "Unicorn 手機殼"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0339106141715",
								"productName": "(單個/單組) i 線套 無掛勾 傳輸線保護套 iPhone micro傳輸線USB 充電線 耳機線 iphone6 plus",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/jtfWnVUzcn8BuWkjst_KVg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0339106141715-item-2729xf3x0600x0600-m.jpg",
								"saleRank7": 6,
								"price": 341,
								"store": {
									"storeId": "hungstore",
									"storeName": "HUNG"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0391117596749",
								"productName": "經濟部國家認證合格超輕薄鋁合金二代mB-20000m行動電源 適用於任何手機平板",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/o100OZXSxIAcPqE9Z0TjSQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0391117596749-item-8634xf3x0640x0640-m.jpg",
								"saleRank7": 6,
								"price": 490,
								"store": {
									"storeId": "sexyup",
									"storeName": "Sexy up"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p039174352162",
								"productName": "行動電源 20000mAh大容量合金聚鋰合物電池行動電源(兩件1000元)",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/189sF_LRCy6K0t3AEf2gfw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p039174352162-item-8534xf3x0399x0407-m.jpg",
								"saleRank7": 6,
								"price": 390,
								"store": {
									"storeId": "sexyup",
									"storeName": "Sexy up"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0843126404663",
								"productName": "iPhone6S/6S+/I7/I7PLUS 第二代 背蓋式 行動電源 移動電源 超輕薄 手機殼行動充 保護套",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/a9szCG.r9yy_WjIJwMcc5g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0843126404663-item-1627xf3x0600x0600-m.jpg",
								"saleRank7": 6,
								"price": 790,
								"store": {
									"storeId": "appletree88",
									"storeName": "蘋果樹日韓配件"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0036126677167",
								"productName": "【coni shop】超薄12000mAh 聚合物行動電源 防爆聚合物電芯適用所有手機和平板",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/EI3QYnTHzdlq5EFMMZ892A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0036126677167-item-2223xf3x0600x0450-m.jpg",
								"saleRank7": 5,
								"price": 150,
								"store": {
									"storeId": "conishop",
									"storeName": "coni shop"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p010078742833",
								"productName": "蘋果行動電源 15800mah 獨家首賣 超薄聚合物 多項官方認證標章 盡速搶購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/JsrHDnhA_J1NpA5NimjM5Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p010078742833-item-4928xf3x0600x0600-m.jpg",
								"saleRank7": 5,
								"price": 990,
								"store": {
									"storeId": "airraid",
									"storeName": "ishop 鑽飾界"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p018789612169",
								"productName": "小米原廠行動電源【10000mAh】C5 Z3 Z2 M4 M7 M8 M9 E9+ A9 NOTE3 NOTE5 S5 D838 G3 G4 iPhone6 NOTE4 iPad Air S6 Ed",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/IZLN867WPZcf4N4B74doHg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p018789612169-item-5545xf3x0600x0545-m.jpg",
								"saleRank7": 5,
								"price": 499,
								"store": {
									"storeId": "wearmall",
									"storeName": "葳爾洋行購物網wear"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p018796151107",
								"productName": "【送原廠保護套】ASUS ZenPower 10050 原廠行動電源 Z2 V10 Z5 Z3 A9 E9+ NOTE3 NOTE5 G4 iPhone6 NOTE4 iPad S6 Edge J7",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/AYL1YaJ6J.Ui_kZeo.z3_g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p018796151107-item-0015xf3x0600x0571-m.jpg",
								"saleRank7": 5,
								"price": 499,
								"store": {
									"storeId": "wearmall",
									"storeName": "葳爾洋行購物網wear"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p029154888904",
								"productName": "行動電源20000 mah 送全套配件 移動電源 隨身電源 台灣製造 有千萬產險 支援:LG G2.gpro2",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/4le4CCmj._WCl035GywexA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p029154888904-item-4019xf3x0600x0600-m.jpg",
								"saleRank7": 5,
								"price": 366,
								"store": {
									"storeId": "diff",
									"storeName": "DIFF"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0339121432908",
								"productName": "【PB】超薄金屬行動電源 手機移動電源 充電 聚合物12000mAh 充電寶 薄米",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/AEiueJ898sMBH4myp418hA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0339121432908-item-5003xf3x0750x0750-m.jpg",
								"saleRank7": 5,
								"price": 209,
								"store": {
									"storeId": "hungstore",
									"storeName": "HUNG"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0395128086753",
								"productName": "10000mAh 大容量 充電手機殼 行動電源 iPhone6/6s/6plus/iPhone7/7plus ♡ Miss H 手機殼",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/XOz7zjr.835zZyledG.ctQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0395128086753-item-5596xf3x0600x0600-m.jpg",
								"saleRank7": 5,
								"price": 416,
								"store": {
									"storeId": "missh",
									"storeName": "Miss H 手機殼"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0455103071059",
								"productName": "【立即出貨】【贈送保護套】官網正品 原廠同步 全新小米行動電源 20000mah",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/iXgWmd.tJ1hcq3Nn3bhRFQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0455103071059-item-2012xf3x0766x0757-m.jpg",
								"saleRank7": 5,
								"price": 932,
								"store": {
									"storeId": "12345",
									"storeName": "OneTwo水Phone"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p047087821903",
								"productName": "【現貨】小米手機平板通用充電品牌小米移動行動大容量移動電源10400",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Dm9Iat3o_rnWtK.yBHhbBg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p047087821903-item-9179xf3x0437x0600-m.jpg",
								"saleRank7": 5,
								"price": 379,
								"store": {
									"storeId": "miss.sugar",
									"storeName": "MISS.SUGAR"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0743128116110",
								"productName": "【OPEN ! iT】原廠 公司貨 小米 行動電源2 10000 mah 2代  保護套 快充 移動電源 2A",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/1TaLaTcqkTk2eKnn4zYC_g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0743128116110-item-0517xf3x1400x1400-m.jpg",
								"saleRank7": 5,
								"price": 499,
								"store": {
									"storeId": "musekr",
									"storeName": "創新時代數碼有限公司"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0815126306255",
								"productName": "行動電源.晚安插畫螢光移動電源禮物包-10000 mAh.充電器.隨身電源.禮物 TK1401【ABBY】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/AkvyqT2cc2pWba.ULmda8w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0815126306255-item-3963xf3x0600x0600-m.jpg",
								"saleRank7": 5,
								"price": 800,
								"store": {
									"storeId": "abbybag",
									"storeName": "ABBY"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0990112155826",
								"productName": "【PB 錢包】行動電源20000MAH 移動電源 20000毫安2萬  使用micro usb充電 note5 j7 2016 r9 plus note3",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/9SkY6gdkOHy6Bz2XFjdy5Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0990112155826-item-8326xf3x0750x0750-m.jpg",
								"saleRank7": 5,
								"price": 286,
								"store": {
									"storeId": "hungmo",
									"storeName": "糖心牛仔"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0088130823896",
								"productName": "【iVENOR】獨家日本專利二代強效塑崩錠60錠 效期2019【淨妍美肌】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/UdiP7dtoh98nre6EvwaSzA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0088130823896-item-3774xf3x0450x0463-m.jpg",
								"saleRank7": 15,
								"price": 555,
								"store": {
									"storeId": "ap",
									"storeName": "淨妍美肌"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p048683956432",
								"productName": "SUNTORY 三得利 Milcolla 次世代蜜露珂娜 膠原蛋白(30包盒裝)【小三美日】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/dtWrdOzhx.LtoNwgFK_MjA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048683956432-item-0013xf3x0600x0600-m.jpg",
								"saleRank7": 15,
								"price": 1690,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p066244835790",
								"productName": "易珈生技 纖Q好手藝 紅豆水/綠豆水/薏仁水 30天份 沖泡飲品/團購美食  ◆86小舖◆",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Bs8qT11YWd1vbnk6hApYlg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p066244835790-item-3359xf3x0700x0700-m.jpg",
								"saleRank7": 14,
								"price": 299,
								"store": {
									"storeId": "86shops",
									"storeName": "86小舖"
								}
							}
						}]
					}, {
						"categoryName": "夏日美裙熱銷榜",
						"storeRanks": [{
							"storeId": "miu-star",
							"storeName": "Miu-Star"
						}, {
							"storeId": "jacky5318",
							"storeName": "糖罐子"
						}, {
							"storeId": "lulus",
							"storeName": "LuLu’s"
						}, {
							"storeId": "bigi0107888",
							"storeName": "Rainbow Shop"
						}, {
							"storeId": "mayuki0920",
							"storeName": "東京著衣"
						}, {
							"storeId": "pufii",
							"storeName": "PUFII"
						}, {
							"storeId": "joyce.shop",
							"storeName": "JOYCE SHOP"
						}, {
							"storeId": "obdesign",
							"storeName": "OB嚴選品牌旗艦店"
						}, {
							"storeId": "basezoo",
							"storeName": "BASEZOO貝思奇"
						}, {
							"storeId": "queenshop",
							"storeName": "Queen shop"
						}, {
							"storeId": "airspace",
							"storeName": "AIR SPACE"
						}, {
							"storeId": "eason",
							"storeName": "EASON SHOP"
						}, {
							"storeId": "konen2",
							"storeName": "柯能時尚二店"
						}, {
							"storeId": "bai",
							"storeName": "BAI e-shop"
						}, {
							"storeId": "bobo.",
							"storeName": "BOBO小中大尺碼"
						}, {
							"storeId": "ifairies",
							"storeName": "i-fairies"
						}, {
							"storeId": "applestarry",
							"storeName": "蘋果星沙"
						}, {
							"storeId": "aaa1219",
							"storeName": "shiny藍格子"
						}, {
							"storeId": "hungstore",
							"storeName": "HUNG"
						}, {
							"storeId": "style9",
							"storeName": "PINK CHIC"
						}, {
							"storeId": "kemei",
							"storeName": "克妹Ke-Mei"
						}, {
							"storeId": "koreaq",
							"storeName": "Korea Q"
						}, {
							"storeId": "mumushop",
							"storeName": "MUMUSHOP"
						}, {
							"storeId": "jilliko",
							"storeName": "潘克拉"
						}, {
							"storeId": "cynthiakorea",
							"storeName": "Cynthia Fashion"
						}, {
							"storeId": "liu",
							"storeName": "小咪的店"
						}],
						"productRanks": [{
							"rankStatus": null,
							"product": {
								"productId": "p0000127307987",
								"productName": "【五折價$199】糖罐子純色細褶縮腰長裙→預購【SS1410】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/YEBPRXYG4Pb.mkQw4OQEBA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000127307987-item-4956xf3x0600x0600-m.jpg",
								"saleRank7": 99,
								"price": 199,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0084126273439",
								"productName": "MIUSTAR 質感親膚棉料壓褶鬆緊長裙(共3色)【NE0592LS】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/eg0GmvjxwTqLO17itJ7pZQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126273439-item-4203xf3x1000x1000-m.jpg",
								"saleRank7": 99,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0084126815837",
								"productName": "MIUSTAR 氣質滿分附編織腰帶中長雪紡圓裙(共4色)【NE0739LS】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/GODZ2UCslHciMlHSusUdGA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126815837-item-7907xf3x1000x1000-m.jpg",
								"saleRank7": 77,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084125752254",
								"productName": "MIUSTAR 簡約舒適傘擺鬆緊棉質長裙(共2色)【ND0442RR】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/HCnL.ZT0tUaGGKNJAEAzeA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084125752254-item-7999xf3x1000x1000-m.jpg",
								"saleRank7": 75,
								"price": 180,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0000124814750",
								"productName": "【五折價$199】糖罐子純色縮腰傘擺長裙→預購【SS1393】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/kFXBIJIdv3invLhREslK_Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000124814750-item-0131xf3x0600x0600-m.jpg",
								"saleRank7": 57,
								"price": 199,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084126273847",
								"productName": "MIUSTAR 唯美飄逸雙層雪紡鬆緊長裙(共1色)【ND1759PW】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/t8Gi4pTRDpihRHS90kUftw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126273847-item-4092xf3x1000x1000-m.jpg",
								"saleRank7": 57,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084129085921",
								"productName": "MIUSTAR 韓國復古A字附編織皮帶鬆緊牛仔長裙(共2色)【ND2532RL】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/FShBI_cvQ0pFXl7ZhDFnNA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084129085921-item-8874xf3x0600x0600-m.jpg",
								"saleRank7": 54,
								"price": 249,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084128587505",
								"productName": "MIUSTAR 三件式！細肩背心+雙層荷葉雪紡襯衫+直條棉質裙(共2色)【NE1156SX】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/81qDY9FypK3oHxSN8UCg2A--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084128587505-item-4294xf3x1000x1000-m.jpg",
								"saleRank7": 41,
								"price": 499,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084129673625",
								"productName": "MIUSTAR 韓國視覺細腿格紋前綁式不規則鬆緊短裙(共2色)【NE1519GW】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/S7dISjqsZRKuPwrTlMejLA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084129673625-item-1738xf3x1000x1000-m.jpg",
								"saleRank7": 41,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0084124132770",
								"productName": "＜春裝上市＞MIUSTAR  四排釦鬆緊傘襬牛仔短裙(共2色)【NE0297LS】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/McSDZ40RuwLPvhhz6FCedQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084124132770-item-2442xf3x1000x1000-m.jpg",
								"saleRank7": 40,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0084126826291",
								"productName": "MIUSTAR 純色好搭款素面彈力後開衩合身棉質長裙(共5色)【NE0772RE】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/zS5CQ6GRQZfzs0DvRGzmvw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126826291-item-7544xf3x0600x0600-m.jpg",
								"saleRank7": 39,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084106909536",
								"productName": "MIUSTAR 正韓．假兩件簡約百搭側開岔棉質長裙(共2色)【ND2468PE】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/yu_7FPDOnJkBSHlNGH16Lw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084106909536-item-3848xf3x1000x1000-m.jpg",
								"saleRank7": 37,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0462131125249",
								"productName": "LULUS-P金釦素面短裙M-L-４色  現+預【05011059】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/9V0abttf3RVWnaJxBhpAgw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0462131125249-item-5207xf3x0600x0600-m.jpg",
								"saleRank7": 36,
								"price": 195,
								"store": {
									"storeId": "lulus",
									"storeName": "LuLu’s"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p094084684576",
								"productName": "[75折專區] 韓系，素面百折短裙(四M-L)-貝思奇",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/VEHxw88rOv_76XCP2Aunng--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p094084684576-item-3897xf3x1000x1000-m.jpg",
								"saleRank7": 33,
								"price": 353,
								"store": {
									"storeId": "basezoo",
									"storeName": "BASEZOO貝思奇"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p000071827930",
								"productName": "糖罐子＊原價280 特價179＊縮腰彈力純色素面長裙→預購【SS1149】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/aDIMnNUH0Sp8.4Xr3bsPWg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p000071827930-item-8900xf3x0500x0500-m.jpg",
								"saleRank7": 32,
								"price": 179,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084123679368",
								"productName": "！2/3號後出貨款！《春裝上市》MIUSTAR 開岔彈力合身棉質長裙(共2色)【ND1629LS】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/yLVvj90Y5e4rMs4bwnH0xw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084123679368-item-4525xf3x1000x1000-m.jpg",
								"saleRank7": 31,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0084126815897",
								"productName": "MIUSTAR 韓版壓褶腰鬆緊吊帶雪紡長裙(共2色)【NE0731LS】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/DxqMYg8foeSMdTMYiOBYmA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126815897-item-2548xf3x1000x1000-m.jpg",
								"saleRank7": 31,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0984126962243",
								"productName": "純棉拼接百褶網紗背心襯裙-J-Rainbow【A3003160】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/KcXMjAm.JpGGziqs_JHxnw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0984126962243-item-4471xf3x0500x0500-m.jpg",
								"saleRank7": 31,
								"price": 195,
								"store": {
									"storeId": "bigi0107888",
									"storeName": "Rainbow Shop"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0984127570306",
								"productName": "好感多色鬆緊排釦A字裙-K-Rainbow【A391050】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/KaxZ2WYR4HcWiuruPibisg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0984127570306-item-1123xf3x0500x0500-m.jpg",
								"saleRank7": 31,
								"price": 195,
								"store": {
									"storeId": "bigi0107888",
									"storeName": "Rainbow Shop"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0000128583832",
								"productName": "【五折價$225】糖罐子韓品‧車線蝴蝶結口袋縮腰過膝裙→預購【SS1412】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/j7_ClE.j6B_786AP7iMA6Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000128583832-item-9008xf3x0600x0600-m.jpg",
								"saleRank7": 28,
								"price": 225,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p059078545955",
								"productName": "長裙/褲裙-BOBO小中大尺碼【712】鬆緊綁帶棉長裙/褲裙-共4色-S-5L",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/sFwEc_MvB5rtn0rL_7POzA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p059078545955-item-1554xf3x0600x0600-m.jpg",
								"saleRank7": 27,
								"price": 207,
								"store": {
									"storeId": "bobo.",
									"storeName": "BOBO小中大尺碼"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084107837522",
								"productName": "MIUSTAR 假兩件式前側斜開岔休閒棉質長裙(共2色)【ND2718PE】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/FanCjPzFFTJekahmg9X9sw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084107837522-item-8075xf3x1000x1000-m.jpg",
								"saleRank7": 26,
								"price": 190,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0144110356618",
								"productName": "一字領 露肩一字領透紗點點拼接上衣 2色 - PUFII 0721 現+預 夏【CP10824】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/3sSzG8Kf_VOJuzDHECwJuw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0144110356618-item-5727xf3x0600x0600-m.jpg",
								"saleRank7": 26,
								"price": 245,
								"store": {
									"storeId": "pufii",
									"storeName": "PUFII"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0379118407042",
								"productName": "短裙 優雅女神蕾絲窄短裙2色 -AIR SPACE",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/iTadcnMf5.c3mBHCMQVNjg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0379118407042-item-1778xf3x0600x0600-m.jpg",
								"saleRank7": 26,
								"price": 290,
								"store": {
									"storeId": "airspace",
									"storeName": "AIR SPACE"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0000130957201",
								"productName": "【五折價$199】糖罐子純色編織腰帶縮腰長裙→預購【SS1408】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/oOQgeMo8ed_IFEBeTCEN3w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000130957201-item-3682xf3x0600x0600-m.jpg",
								"saleRank7": 25,
								"price": 199,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0084129087449",
								"productName": "MIUSTAR 韓國高級彩色繡花挺版A字西裝布短裙(共2色，M-L)【NE1323SX】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/pvnOZngeJhZjGKk_uytOdg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084129087449-item-2022xf3x1000x1000-m.jpg",
								"saleRank7": 23,
								"price": 249,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0000128590991",
								"productName": "【五折價$280】糖罐子車線口袋後縮腰單寧及膝裙→預購【SS1411】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/xyuByv7Sv73XnivHBJMAwg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000128590991-item-5828xf3x0600x0600-m.jpg",
								"saleRank7": 22,
								"price": 299,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0084129674095",
								"productName": "MIUSTAR 刷破單邊花刺繡下抽鬚牛仔裙(共1色，S-XL)【NE1500PW】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/tqCKb_P4Pe7W4gkFvIP2vQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084129674095-item-3810xf3x1000x1000-m.jpg",
								"saleRank7": 22,
								"price": 299,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084130337261",
								"productName": "MIUSTAR 正韓．曲線彈力直坑紋開衩長裙(共2色)【NE1568RR】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/_Qfq.GxbdFk.9VDTTF0bqw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084130337261-item-7393xf3x1000x1000-m.jpg",
								"saleRank7": 22,
								"price": 160,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0462129843573",
								"productName": "LULUS-J自訂款-側拉鍊百褶短裙S-M-７色  現+預【05011031】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/c8Py2Z.ZiEfhUtY769ju8Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0462129843573-item-9813xf3x0600x0600-m.jpg",
								"saleRank7": 22,
								"price": 195,
								"store": {
									"storeId": "lulus",
									"storeName": "LuLu’s"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0000125371238",
								"productName": "糖罐子＊原價299 特價188＊條紋口袋抽繩縮腰及膝裙→預購【SS1275】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/RPHfwgvHfVCj99phG651kg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000125371238-item-0145xf3x0600x0600-m.jpg",
								"saleRank7": 21,
								"price": 188,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p014483626530",
								"productName": "套裝兩件式 素面雙口袋棉麻上衣+鳳梨綁帶短褲裙 2色  - 帕妃PUFII 0813 現+預 秋【BP8632】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/qcHHBVftZ5wbaHLQx2e_qw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p014483626530-item-3636xf3x0600x0600-m.jpg",
								"saleRank7": 21,
								"price": 299,
								"store": {
									"storeId": "pufii",
									"storeName": "PUFII"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084128587061",
								"productName": "MIUSTAR 親膚材質橫條抽繩雙口袋棉質長裙(共2色)【NE1114RR】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/GR1MupZ3sOAzALEezfwVyA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084128587061-item-3077xf3x1000x1000-m.jpg",
								"saleRank7": 20,
								"price": 180,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0084124132768",
								"productName": "＜春裝上市＞MIUSTAR 復古高腰排釦星星銅釦牛仔短裙(共2色)【ND0090LS】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Mrw1A7H7SfK7m8C6FY9SOQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084124132768-item-0530xf3x1000x1000-m.jpg",
								"saleRank7": 18,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084126273910",
								"productName": "MIUSTAR 橫條紋抽繩長裙(共2色)【ND0805PE】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/TVhK1t3xEUvBDNShWUt8fw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126273910-item-4131xf3x0600x0600-m.jpg",
								"saleRank7": 18,
								"price": 180,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0084129674044",
								"productName": "MIUSTAR 東大門設計款不規則開衩車線鬆緊長裙(共2色)【NE1518GW】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/iDcsFm9jR3UqNmRHh2Uxzg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084129674044-item-0231xf3x1000x1000-m.jpg",
								"saleRank7": 18,
								"price": 249,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0144130442582",
								"productName": "折價券-100★PUFII-牛仔裙 顯瘦A字抽鬚丹寧彈力牛仔裙 4色- 0427 現+預 春【CP12590】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/D8CJllQWBoWIaeg5WdTcIA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0144130442582-item-6250xf3x0600x0600-m.jpg",
								"saleRank7": 18,
								"price": 230,
								"store": {
									"storeId": "pufii",
									"storeName": "PUFII"
								}
							}
						}, {
							"rankStatus": "up",
							"product": {
								"productId": "p0000124811487",
								"productName": "老闆訂錯價!!!糖罐子＊原價499 特價225＊直條紋縮腰口袋長裙→黑底白 預購【SS1397】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/nsg04RTxmNfKlzBUKIdoTw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000124811487-item-0070xf3x0600x0600-m.jpg",
								"saleRank7": 17,
								"price": 225,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084130337763",
								"productName": "MIUSTAR 交叉式鬆緊腰魚尾直條壓紋雪紡魚尾裙(共2色)【NE1617SX】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/rvGoIdxrQtbIdw_YJBTh8g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084130337763-item-3663xf3x1000x1000-m.jpg",
								"saleRank7": 17,
								"price": 350,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0462129222337",
								"productName": "LULUS-P割破缺口斜紋短裙S-L-２色  現+預【05011035】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/vYpf.MPtnJUelyhfsPqIXw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0462129222337-item-8683xf3x0600x0600-m.jpg",
								"saleRank7": 17,
								"price": 297,
								"store": {
									"storeId": "lulus",
									"storeName": "LuLu’s"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0084115805462",
								"productName": "MIUSTAR 光滑絲柔傘狀高腰中長裙(共2色)【ND4403SX】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/RIp3KFlr6x9_fHFv0vDx3Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084115805462-item-1878xf3x0600x0600-m.jpg",
								"saleRank7": 16,
								"price": 350,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084130337795",
								"productName": "MIUSTAR 韓國大口袋單邊開衩可調式牛仔吊帶裙(共2色，S-L)【NE1541EE】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/ByR.JRgjFvdMjmoPbwOqHw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084130337795-item-0195xf3x1000x1000-m.jpg",
								"saleRank7": 16,
								"price": 299,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0501106550079",
								"productName": "EASON SHOP(GT3454)夏裝韓國寬鬆顯瘦潮純色素色單色水洗口袋牛仔裙背帶裙短裙連衣裙連身裙牛仔丹寧",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/7hc5q_FO97I3n3ozJG0ISQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0501106550079-item-1383xf3x0614x0618-m.jpg",
								"saleRank7": 16,
								"price": 199,
								"store": {
									"storeId": "eason",
									"storeName": "EASON SHOP"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0940118392331",
								"productName": "[新品75折] 配色格紋百折裙.百摺裙(3色S-L)-貝思奇",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/6z4VGtvJuNNDV2YqoaE9OQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0940118392331-item-4442xf3x1000x1000-m.jpg",
								"saleRank7": 16,
								"price": 375,
								"store": {
									"storeId": "basezoo",
									"storeName": "BASEZOO貝思奇"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0084126815902",
								"productName": "MIUSTAR 車線大口袋腰鬆緊排釦斜紋布短裙(共3色)【NE0732LS】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/VcR2LQa0YzTdRZZoxxodew--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084126815902-item-5587xf3x1000x1000-m.jpg",
								"saleRank7": 15,
								"price": 199,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p0084128587530",
								"productName": "MIUSTAR 韓國清新壓褶吊帶印花雪紡長裙(共2色)【NE1140SR】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/CmmRVWVZXUnUWD0dsMMOFw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084128587530-item-9241xf3x1000x1000-m.jpg",
								"saleRank7": 15,
								"price": 299,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084129674108",
								"productName": "MIUSTAR 韓國一片式可調綁帶印花壓紋長裙(共3色)【NE1516GW】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/l71_UNGbTF8X95giYPgxsA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084129674108-item-5934xf3x1000x1000-m.jpg",
								"saleRank7": 15,
								"price": 249,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0000129582608",
								"productName": "糖罐子＊現折100元＊車線蝴蝶結後縮腰單寧短裙→預購【SS1418】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/QQTNVL6_7duK8Ol0Q8pf4g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0000129582608-item-5562xf3x0600x0600-m.jpg",
								"saleRank7": 14,
								"price": 199,
								"store": {
									"storeId": "jacky5318",
									"storeName": "糖罐子"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084124132657",
								"productName": "＜春裝上市＞MIUSTAR 俏皮五顆前釦式銅釦牛仔吊帶裙(共2色)【ND0490SX】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/JYsctl306_3lnyWgWP_MNw--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084124132657-item-7254xf3x1000x1000-m.jpg",
								"saleRank7": 14,
								"price": 299,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0084130956132",
								"productName": "MIUSTAR 歐美女伶飽和色打摺大傘擺鬆緊中裙(共3色)【NE1800LC】預購",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/HG53jbm.NsnvCLSTw._ttA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0084130956132-item-2836xf3x1000x1000-m.jpg",
								"saleRank7": 14,
								"price": 395,
								"store": {
									"storeId": "miu-star",
									"storeName": "Miu-Star"
								}
							}
						}, {
							"rankStatus": null,
							"product": {
								"productId": "p094099174837",
								"productName": "[單寧65折]  牛仔裋裙-A字開釦口袋(4色S.M)-貝思奇",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/pH846jkKsqRjBL2B_isI7Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p094099174837-item-4670xf3x1000x1000-m.jpg",
								"saleRank7": 14,
								"price": 299,
								"store": {
									"storeId": "basezoo",
									"storeName": "BASEZOO貝思奇"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0395128086753",
								"productName": "10000mAh 大容量 充電手機殼 行動電源 iPhone6/6s/6plus/iPhone7/7plus ♡ Miss H 手機殼",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/XOz7zjr.835zZyledG.ctQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0395128086753-item-5596xf3x0600x0600-m.jpg",
								"saleRank7": 5,
								"price": 416,
								"store": {
									"storeId": "missh",
									"storeName": "Miss H 手機殼"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0455103071059",
								"productName": "【立即出貨】【贈送保護套】官網正品 原廠同步 全新小米行動電源 20000mah",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/iXgWmd.tJ1hcq3Nn3bhRFQ--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0455103071059-item-2012xf3x0766x0757-m.jpg",
								"saleRank7": 5,
								"price": 932,
								"store": {
									"storeId": "12345",
									"storeName": "OneTwo水Phone"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p047087821903",
								"productName": "【現貨】小米手機平板通用充電品牌小米移動行動大容量移動電源10400",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Dm9Iat3o_rnWtK.yBHhbBg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p047087821903-item-9179xf3x0437x0600-m.jpg",
								"saleRank7": 5,
								"price": 379,
								"store": {
									"storeId": "miss.sugar",
									"storeName": "MISS.SUGAR"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0743128116110",
								"productName": "【OPEN ! iT】原廠 公司貨 小米 行動電源2 10000 mah 2代  保護套 快充 移動電源 2A",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/1TaLaTcqkTk2eKnn4zYC_g--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0743128116110-item-0517xf3x1400x1400-m.jpg",
								"saleRank7": 5,
								"price": 499,
								"store": {
									"storeId": "musekr",
									"storeName": "創新時代數碼有限公司"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0815126306255",
								"productName": "行動電源.晚安插畫螢光移動電源禮物包-10000 mAh.充電器.隨身電源.禮物 TK1401【ABBY】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/AkvyqT2cc2pWba.ULmda8w--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0815126306255-item-3963xf3x0600x0600-m.jpg",
								"saleRank7": 5,
								"price": 800,
								"store": {
									"storeId": "abbybag",
									"storeName": "ABBY"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0990112155826",
								"productName": "【PB 錢包】行動電源20000MAH 移動電源 20000毫安2萬  使用micro usb充電 note5 j7 2016 r9 plus note3",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/9SkY6gdkOHy6Bz2XFjdy5Q--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0990112155826-item-8326xf3x0750x0750-m.jpg",
								"saleRank7": 5,
								"price": 286,
								"store": {
									"storeId": "hungmo",
									"storeName": "糖心牛仔"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p0088130823896",
								"productName": "【iVENOR】獨家日本專利二代強效塑崩錠60錠 效期2019【淨妍美肌】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/UdiP7dtoh98nre6EvwaSzA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p0088130823896-item-3774xf3x0450x0463-m.jpg",
								"saleRank7": 15,
								"price": 555,
								"store": {
									"storeId": "ap",
									"storeName": "淨妍美肌"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p048683956432",
								"productName": "SUNTORY 三得利 Milcolla 次世代蜜露珂娜 膠原蛋白(30包盒裝)【小三美日】",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/dtWrdOzhx.LtoNwgFK_MjA--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p048683956432-item-0013xf3x0600x0600-m.jpg",
								"saleRank7": 15,
								"price": 1690,
								"store": {
									"storeId": "s3",
									"storeName": "小三美日"
								}
							}
						}, {
							"rankStatus": "in",
							"product": {
								"productId": "p066244835790",
								"productName": "易珈生技 纖Q好手藝 紅豆水/綠豆水/薏仁水 30天份 沖泡飲品/團購美食  ◆86小舖◆",
								"largeMainImageUrl": "https://s.yimg.com/ut/api/res/1.2/Bs8qT11YWd1vbnk6hApYlg--/YXBwaWQ9eXR3bWFsbDtoPTYwMDtxPTgxO3c9NjAw/http://imgcld.zenfs.com:80/ps_image_prod/item/p066244835790-item-3359xf3x0700x0700-m.jpg",
								"saleRank7": 14,
								"price": 299,
								"store": {
									"storeId": "86shops",
									"storeName": "86小舖"
								}
							}
						}]
					}]
				}
			}
		}
	}
}
```