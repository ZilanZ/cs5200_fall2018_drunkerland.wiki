## Home screen  
(1) Please clone our repository.  
(2) Open package cs5200_fall2018_finalproject_drunkerland at STS, and open package drunker-land-client at Webstorm.  
(3) Run both application simultaneously, and you can visit our home screen at http://localhost:4200  

## Login  
(1) Click on the button LOGIN;  
(2) Enter username and password;  
(3) Click on the button Login.  

## Register  
(1) Click on the button REGISTER;  
(2) Enter first name, last name, username and password;  
(3) Click on the button Register.  

## Profile  
(1) For a supplier, using API updateSupplierById (http://localhost:8080/rest/api/suppliers/{id}) with PUT method.  
(2) For a vendor, using API updateVendorById (http://localhost:8080/rest/api/vendors/{id}) with PUT method.  
(3) For a consumer, using API updateConsumerById (http://localhost:8080/rest/api/consumers/{id}) with PUT method.  
(4) For a reviewer, using API updateReviewerById (http://localhost:8080/rest/api/reviewers/{id}) with PUT method.
  
## Search    
(1) Select one attribute you concern about, and enter the attribute value;   
  
## Search Results  
(1) After finishing entering the searching condition, click on the search button, the result set will be present.  

## Details View  
(1) After result set was present, click on the drop down arrow, the detail view will be present.  

## Web Service / Imported Data  
We apply a public web API service (https://api.globalwinescore.com/search/) on programmable web. It provides all information of wines. In order to show detail information of each wine in a page. We plan to insert an link between wine name(show in our page) and the corresponding URL that sends a request to show all information in public web service.

We plan to map link of each wine object to the public service directly. When user click name of one wine, it will send a GET request to public web service and return result of GET request. In this way, user can see all detail information of wines dynamically.


 
