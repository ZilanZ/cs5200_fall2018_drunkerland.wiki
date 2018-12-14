## Admin Domain Object CRUD Test
test Admins CRUDing a domain object:

1. 

## Admin User Administration Test
test administering at least one type of user:

1.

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

## End User 4 CRUD (dan/dan) Test
