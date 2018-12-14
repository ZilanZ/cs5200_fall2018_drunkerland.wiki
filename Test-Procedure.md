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
1. Placing an order  
Using API addOrderForConsumer (http://localhost:8080/rest/api/consumers/{cId}/order/{oId}) with PUT method.  
(cId refers to consumer.id and oId refers to order.id)  
2. Follow a reviewer  
Using API createFollow2 (http://localhost:8080/rest/api/follows/{cId}/follow/{rId}) with POST method.  
(cId refers to consumer.id and rId refers to reviewer.id)  

## End User 2 CRUD (bob/bob) Test

## End User 3 CRUD (charlie/charlie) Test

## End User 4 CRUD (dan/dan) Test
