## Admin Domain Object CRUD Test
test Admins CRUDing a domain object:

1. CRUD Stock  
(1) Create a stock  
Using API createStock (http://localhost:8080/rest/api/stocks) with POST method.    
Using API addStockForWine (http://localhost:8080/rest/api/wines/{wId}/stock/{stId}) with PUT method.  
(wId refers to wine.id and stId refers to stock.id).   
Using API addStockForVendor (http://localhost:8080/rest/api/vendors/{vId}/stock/{stId}) with PUT method.  
(vId refers to vendor.id and stId refers to stock.id).  
Using API addItemToStock (http://localhost:8080/rest/api/stocks/{stId}/item/{iId}) with PUT method.  
(stId refers to stock.id and iId refers to item.id).  
(2) Retrieve a stock or stocks  
Using API findAllStocks (http://localhost:8080/rest/api/stocks) with GET method.  
Using API findStockById (http://localhost:8080/rest/api/stocks/{id}) with GET method.  
Using API findStocksByAvailable (http://localhost:8080/rest/api/stocks/available) with GET method.  
Using API findStocksByVendor (http://localhost:8080/rest/api/stocks/vendor) with POST method.  
Using API findStocksByWine (http://localhost:8080/rest/api/stocks/wine) with POST method.  
(3) Update a stock  
Using API updateStockById (http://localhost:8080/rest/api/stocks/{id}) with PUT method.  
(4)Delete a stock  
Using API deleteStockById (http://localhost:8080/rest/api/stocks/{id}) with DELETE method.  

## Admin User Administration Test
test administering at least one type of user:

1. CRUD Supplier  
(1) Create a supplier  
Using API createSupplier (http://localhost:8080/rest/api/suppliers) with POST method.  
(2) Retrieve a supplier or suppliers  
Using API findAllSuppliers (http://localhost:8080/rest/api/suppliers) with GET method.  
Using API findSupplierById (http://localhost:8080/rest/api/suppliers/{id}) with GET method.  
Using API findSupplierByName (http://localhost:8080/rest/api/suppliers/name) with GET method.  
Using API findSupplierByCredential (http://localhost:8080/rest/api/suppliers/auth) with POST method.  
(3) Update a supplier  
Using API updateSupplierById (http://localhost:8080/rest/api/suppliers/{id}) with PUT method.  
(4) Delete a supplier  
Using API deleteSupplierById (http://localhost:8080/rest/api/suppliers/{id}) with DELETE method.  

## Anonymous User Requirement Test
1. Searching for wines  
(1) Select one attribute you concern about, and enter the attribute value;   
(2) Click on the search button, the result set will be present.  
2. Login in  
(1) Click on the button LOGIN;  
(2) Enter username and password;  
(3) Click on the button Login.  
3. Sign up  
(1) Click on the button REGISTER;  
(2) Enter first name, last name, username and password;  
(3) Click on the button Register.  

## End User 1 CRUD (alice/alice) Test  
1. CRUD Order  
(1) Create an order  
Using API createOrder (http://localhost:8080/rest/api/orders) with POST method.   
Using API addOrderForConsumer (http://localhost:8080/rest/api/consumers/{cId}/order/{oId}) with PUT method.  
(cId refers to consumer.id and oId refers to order.id).  
Using API addItemToOrder (http://localhost:8080/rest/api/orders/{oId}/item/{iId}) with PUT method.  
(oId refers to order.id and iId refers to item.id).   
Using API addPackageToItem (http://localhost:8080/rest/api/items/{iId}/package/{pId}) with PUT method.  
(iId refers to item.id and pId refers to package.id).  
(2) Retrieve an order or orders  
Using API findAllOrders (http://localhost:8080/rest/api/orders) with GET method.   
Using API findOrderById (http://localhost:8080/rest/api/orders/{id}) with GET method.  
Using API findOrdersForConsumer (http://localhost:8080/rest/api/orders/consumer) with POST method.  
Using API findOrdersByStatus (http://localhost:8080/rest/api/orders/status) with GET method.  
(3) Update an order  
Using API updateOrderById (http://localhost:8080/rest/api/orders/{id}) with PUT method.  
(4) Delete an order  
Using API deleteOrderById (http://localhost:8080/rest/api/orders/{id}) with DELETE method.  
    
2. CRUD Follow  
(1) Create a follow 
Using API createFollow (http://localhost:8080/rest/api/follows) with POST method.  
or Using API createFollow2 (http://localhost:8080/rest/api/follows/{cId}/follow/{rId}) with POST method.  
(cId refers to consumer.id and rId refers to reviewer.id).  
(2) Retrieve an follow or follows  
Using API findAllFollows (http://localhost:8080/rest/api/follows) with GET method.  
Using API findFollowById (http://localhost:8080/rest/api/follows/{id}) with GET method.  
Using API findFollowsByConsumer (http://localhost:8080/rest/api/follows/consumer) with POST method.    
(3) Update a follow  
Using API updateFollowById (http://localhost:8080/rest/api/follows/{id}) with PUT method.     
(4) Delete a follow 
Using API deleteFollowById (http://localhost:8080/rest/api/follows/{id}) with DELETE method. 
## End User 2 CRUD (bob/bob) Test  
1. CRUD Article  
(1) Create an article   
Using API createArticle (http://localhost:8080/rest/api/articles) with POST method.  
Using API addArticleToReviewer (http://localhost:8080/rest/api/reviewers/{rId}/article/{aId}) with PUT method.  
(rId refers to reviewer.id and aId refers to article.id).   
(2) Retrieve an article or articles  
Using API findAllArticles (http://localhost:8080/rest/api/articles) with GET method.  
Using API findArticleById (http://localhost:8080/rest/api/articles/{id}) with GET method.  
Using API findArticleByTitle (http://localhost:8080/rest/api/articles/title) with GET method.   
(3) Update an article  
Using API updateArticleById (http://localhost:8080/rest/api/articles/{id}) with PUT method.  
(4) Delete an article  
Using API deleteArticleById (http://localhost:8080/rest/api/articles/{id}) with DELETE method.  

2. RD Follow  
(1) Retrieve an follow or follows  
Using API findAllFollows (http://localhost:8080/rest/api/follows) with GET method.  
Using API findFollowById (http://localhost:8080/rest/api/follows/{id}) with GET method.  
Using API findFollowsByReviewer (http://localhost:8080/rest/api/follows/reviewer) with POST method.   
(2) Delete a follow 
Using API deleteFollowById (http://localhost:8080/rest/api/follows/{id}) with DELETE method.   
  

## End User 3 CRUD (charlie/charlie) Test  
1. CRUD Wine  
(1) Create a wine  
Using API createWine (http://localhost:8080/rest/api/wines) with POST method.  
Using API addWinesForSupplier (http://localhost:8080/rest/api/suppliers/{sId}/wine/{wId}) with PUT method.   
(sId refers to supplier.id and wId refers to wine.id).  
(2) Retrieve a wine or wines  
Using API findAllWines (http://localhost:8080/rest/api/wines) with GET method.  
Using API findAllWineById (http://localhost:8080/rest/api/wines/{id}) with GET method.  
Using API findWineByName (http://localhost:8080/rest/api/wines/name/{name}) with GET method.  
Using API findWineByVintage (http://localhost:8080/rest/api/wines/vintage/{vintage}) with GET method.   
Using API findWineByColor (http://localhost:8080/rest/api/wines/color/{color}) with GET method.   
Using API findWineByAppellation (http://localhost:8080/rest/api/wines/appellation/{appellation}) with GET method.   
Using API findWineByCountry (http://localhost:8080/rest/api/wines/country/{country}) with GET method.   
Using API findWineByRegion (http://localhost:8080/rest/api/wines/region/{region}) with GET method.   
Using API findWineBetweenScore (http://localhost:8080/rest/api/wines/score) with GET method.   
Using API findWineByDate (http://localhost:8080/rest/api/wines/date) with GET method.  
(3) Update a wine  
Using API updateWineById (http://localhost:8080/rest/api/wines/{id}) with PUT method.  
(4) Delete a wine  
Using API deleteWineById (http://localhost:8080/rest/api/wines/{id}) with DELETE method.

## End User 4 CRUD (dan/dan) Test  
1. CRUD Stock  
(1) Create a stock  
Using API createStock (http://localhost:8080/rest/api/stocks) with POST method.    
Using API addStockForWine (http://localhost:8080/rest/api/wines/{wId}/stock/{stId}) with PUT method.  
(wId refers to wine.id and stId refers to stock.id).   
Using API addStockForVendor (http://localhost:8080/rest/api/vendors/{vId}/stock/{stId}) with PUT method.  
(vId refers to vendor.id and stId refers to stock.id).  
Using API addItemToStock (http://localhost:8080/rest/api/stocks/{stId}/item/{iId}) with PUT method.  
(stId refers to stock.id and iId refers to item.id).  
(2) Retrieve a stock or stocks  
Using API findAllStocks (http://localhost:8080/rest/api/stocks) with GET method.  
Using API findStockById (http://localhost:8080/rest/api/stocks/{id}) with GET method.  
Using API findStocksByAvailable (http://localhost:8080/rest/api/stocks/available) with GET method.  
Using API findStocksByVendor (http://localhost:8080/rest/api/stocks/vendor) with POST method.  
Using API findStocksByWine (http://localhost:8080/rest/api/stocks/wine) with POST method.  
(3) Update a stock  
Using API updateStockById (http://localhost:8080/rest/api/stocks/{id}) with PUT method.  
(4)Delete a stock  
Using API deleteStockById (http://localhost:8080/rest/api/stocks/{id}) with DELETE method. 

