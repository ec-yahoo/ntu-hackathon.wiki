Try it on the public partner YQL endpoint  
(http://partner.yql.yahoo.com:4080/v1/public/yql?format=json&q=`<YOUR_YQL>`)  

You may use `desc <TABLE_NAME>` to query for parameters and samples.  
For example:  
http://partner.yql.yahoo.com:4080/v1/public/yql?format=json&q=desc%20ecstore.app.get_product  
(Please note that the space in the query is URL encoded)


### Available tables

1. [Search products `ecstore.product.search_products`](https://github.com/ec-yahoo/ntu-hackathon/wiki/Search-Products)
2. [Get detailed product info on item page `ecstore.app.get_itempage_product`](https://github.com/ec-yahoo/ntu-hackathon/wiki/Get-Item-page-info)
3. [Get store info `ecstore.store.get_store`](https://github.com/ec-yahoo/ntu-hackathon/wiki/Get-Store)
4. [Search Stores `ecstore.store.search_stores`](https://github.com/ec-yahoo/ntu-hackathon/wiki/Search-Stores)
5. [Get Promotion Feed `ecstore.feed.get_feed WHERE contentTypes="TRENDING_PRODUCTS"`](https://github.com/ec-yahoo/ntu-hackathon/wiki/Get-Promotion-Feed)
6. [Get top rank products `ecstore.category.get_top_ranks`](https://github.com/ec-yahoo/ntu-hackathon/wiki/Get-top-rank-products)
7. `ecstore.app.get_onboarding_store_intro`
8. `ecstore.rnr.product_review where targetType="product" and productId="p09495497669" and start="1" and count="50"`
9. `ecstore.category.get_categories`
10. `ecstore.category.get_category`
11. `ecstore.category.get_parent_categoriesdesc`
12. `ecstore.category.get_sub_categories`
14. `ecstore.app.get_related_items`
15. `ecstore.info.get_zipcode`