Try it on the public partner YQL endpoint  
(http://partner.yql.yahoo.com:4080/v1/public/yql?format=json&q=`<YOUR_YQL>`)  

You may use `desc <TABLE_NAME>` to query for parameters and samples.  
For example:  
http://partner.yql.yahoo.com:4080/v1/public/yql?format=json&q=desc%20ecstore.app.get_product  
(Please note that the space in the query is URL encoded)


### Available tables

01. `ecstore.product.search_products`
2. `ecstore.app.get_itempage_product`
3. `ecstore.store.get_store`
4. `ecstore.store.search_stores`
5. `ecstore.feed.get_feed WHERE contentTypes="TRENDING_PRODUCTS"`
6. `ecstore.category.get_top_ranks`
7. `ecstore.app.get_onboarding_store_intro`
8. `ecstore.rnr.product_review where targetType="product" and productId="p09495497669" and start="1" and count="50"`
9. `ecstore.category.get_categories`
10. `ecstore.category.get_category`
11. `ecstore.category.get_parent_categoriesdesc`
12. `ecstore.category.get_sub_categories`
14. `ecstore.app.get_related_items`
15. `ecstore.info.get_zipcode`