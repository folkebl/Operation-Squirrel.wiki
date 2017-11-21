**Architecture**

****

![](https://user-images.githubusercontent.com/31423914/33047586-3a7c735c-ce1c-11e7-9699-06efb15605aa.png)

The Item Information table stores all of the data about the item.   
   
ItemNumber - the item number is auto incremented for each item that is added to the database.   
Seller Number - This associates the seller with the item.   
Buyer Number, Selling Price - Once the item it bought this column is filled with the buyer number and Selling Price.   
Description, Item Condition, Seller Notes, Starting Bid, Charity - These are all filled in by the seller at the time the item is put into the database.   


*****

![](https://user-images.githubusercontent.com/31423914/33047604-4f3f3946-ce1c-11e7-8614-dea1d2befd11.png)

The registration table keeps track of all of the users. 

Seller Id - This is auto incremented for each user that is registered.      
First name, Last Name - These are required fields when the user is registered.      
email, Phone - these are entered when the user registers and they are not required.   
Buyer/ Seller - This is to determine if the user is just a buyer or seller and buyer.         
Payment - this is a Boolean value and determines if the user has paid for the items they bought.   
Payment for items sold - this is a Boolean value and determines if the user has been paid for the items they sold.   

*****



 # URL's:

localhost://Admin.php   
localhost://AuctionBlock.php   
localhost://PayOut.php   
localhost://Payin.php   
localhost://Payoutcomplete.php   
localhost://Registration.php   
localhost://Reports.php   
localhost://SellersPage.php   
localhost://applications.html       
localhost://index.html   
localhost://payincomplete.php    
localhost://payinupdatepayment.php    
localhost://payoutdatepayment.php    


**See detailed design for more information**