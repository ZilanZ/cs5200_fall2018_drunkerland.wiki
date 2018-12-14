## User to User Relationship
1. Consumer and Reviewer  
A consumer can follow many reviewers, and a reviewer can check out who are following them.  
(For detail steps, please go to [Test Procedure](https://github.com/ZilanZ/cs5200_fall2018_drunkerland/wiki/Test-Procedure) )

## User to Domain Object Relationship
1. Supplier and Wine  
A supplier can produce a wine and add its profile to table Wine.
2. Vendor and Stock  
A vendor has several stocks, and can modify them if needed.
3. Consumer and Order  
A consumer can place an order.
4. Reviewer and Article  
A reviewer can write an article for a wine.  
(For detail steps, please go to [Test Procedure](https://github.com/ZilanZ/cs5200_fall2018_drunkerland/wiki/Test-Procedure) )

## Domain to Domain Object Relationship  
1. Wine and Stock  
A wine can have several stocks.   
2. Wine and Article  
A wine can have relationship with several articles, and an articles can introduce several wines.  
(For detail steps, please go to [Test Procedure](https://github.com/ZilanZ/cs5200_fall2018_drunkerland/wiki/Test-Procedure) )

## One to Many Relationship  
1. Supplier and Wine  
A supplier can produce many kinds of wines.  
2. Vendor and Stock  
A vendor can have several stocks.
3. Consumer and Order  
A consumer can place many orders.
4. Reviewer and Article  
A reviewer can write many articles.
5. Wine and Stock  
A wine can have many stocks.  
(For detail steps, please go to [Test Procedure](https://github.com/ZilanZ/cs5200_fall2018_drunkerland/wiki/Test-Procedure) )  

## Many to Many Relationship
1. Consumer and Reviewer  
A consumer can follow many reviewers, and a reviewer can have many followers.  
(For detail steps, please go to [Test Procedure](https://github.com/ZilanZ/cs5200_fall2018_drunkerland/wiki/Test-Procedure) )  

## Generalization
1. User and Supplier, Vendor, Consumer, Reviewer  
User is the abstract class, and Supplier, Vendor, Consumer and Reviewer are all its children.  
(For detail steps, please go to [Test Procedure](https://github.com/ZilanZ/cs5200_fall2018_drunkerland/wiki/Test-Procedure) )