# **Problem statement:**
We plan to implement an online wine transaction system.  
The system serves for 4 types of commercial users: vendors, customers, suppliers and reviewers.
Each supplier can supply various type of wines for several vendors. Each vendor has its own stocks which store information about wine buying and selling prices, amount of one type of wine and whether it’s available. Customers can place orders to vendors from their shopping basket. After vendor gets an order from customers, they send packages of each items in the corresponding order to customers. Customers can track status of each package for their order by a tracking number. Each order shows the total price, created date and the number of each item. Everyone can check information of wines, including name, color, vintage, appellation, regions and score. Each reviewer can write articles for wines and mark wines.
 
# **Solution:**  
The system serves for 4 types of commercial users:  
_vendors, customers, suppliers and reviewers._  

The system includes 5 object domains:  
_Wine, stock, order, article, package, item._  

**For users:**   
Vendors can:  
* Check stock status;
* Check all orders they get from customers;
* See information of all wines and buy wines from suppliers;  

Customers can:  
* Follow a reviewer;
* Place an order to vendors;
* Track packages;  
 
Suppliers can:  
* Send wines to reviewer to require a review;
* Sell wines to vendors;
* See information of all wines;   

Reviewers can:  
* Write an article to review several wines;
* Buy wines from vendors;
* Mark one wines, change score of wines;  
 
**For objects domains:**  
One order contains several items.  
Each item can be tracked by one package.  
Stock contains information of wines.  
Item comes from stock.  
An article is related to several wines.  

# **Domain Objects:**
Wine (**id integer**,  
 _supplier_id integer_,  
 appellation varchar,  
 color varchar,  
 country varchar,  
 date date,  
 is_primeurs boolean,  
 name varchar,   
 name_url varchar,  
 region varchar,  
 score float,  
 vintage varchar)

Stock (**id integer**,  
 _vendor_id integer_,  
 _wine_id integer_,  
 amount integer,  
 available boolean,  
 purchasing_price float,  
 selling_price float)

Order (**id integer**,  
 _consumer_id integer_,  
 created date,  
 destination varchar,  
 status varchar,  
 total_price float)

Article (**id integer**,  
 _reviewer_id integer_,  
 created date,  
 title varchar,  
 updated date,  
 views integer)

**Primary Key** is **Bold**, and _Foreign Key_ is _Italic_.

# **UML Class Diagram:**  
![UMLClassdiagram](https://raw.githubusercontent.com/wiki/wendy921/hello-world/UMLClassDiagram.jpg)


# **Public API Service:**
 
https://api.globalwinescore.com/search/
 
We apply a public web API service on programmable web. It provides all information of wines.
In order to show detail information of each wine in a page. We plan to insert an link between wine name(show in our page) and the corresponding URL that sends a request to show all information in public web service.  
 
We plan to map link of each wine object to the public service directly. When user click name of one wine, it will send a GET request to public web service and return result of GET request. In this way, user can see all detail information of wines dynamically.
 
 



***
