# Section I- Executing the Project
* Download all files off of the github library under Operation Squirrel. 
* Download a localhost server (XAMPP recommended) 
* Once this software is downloaded, click on the explorer icon located along the right side. 
* Put all of the files into the htdocs folder like so:![](https://user-images.githubusercontent.com/31424083/36645191-9f183d5a-1a2a-11e8-88b7-d65086eefb4a.PNG)
* Go back to the main window of XAMPP. Activate the Apache server and MySQL. Click on the MySQL admin button. This will take you to phpmyadmin. Once in here, copy and paste the script “TABLES” into the box to create the necessary tables. 
* Go to the explorer and click on the file labeled “index.php” from here you can navigate the website fully. 
# Section II- Navigating the Website Functions- Auction Page
 Once you navigate to any of the following pages, the tab in the upper left corner will change to a “home button” that can be used to return to the main page.
* Registration
* Fill in fields to register a user
* There is exception handling to make sure all fields are filled out properly. 
* Once you have put in all information a pop up window will ask if you are done or if you want to sell items.
* Sell Items
* Fill out the fields of the item. 
* Seller Name:Drop down menu of registered users. 
* Description: Describe the item
* Condition: Describe the condition of the item
* Seller Notes: Add any additional seller notes
* Opening Bid: Type in the opening bid amount
* Charity: MArk this box if you want the proceeds to go to charity. 
* Hit done when completed. 
# Auction Block
* Item Number: Enter the item number that was sold. 
* Buyer Number: Enter the registered users number that bought the item. 
* Selling Price: Type in the price that the item was sold for. 
* Hit submit when done. 
# Receive Money
* Select the buy from the drop down menu. A table will show up below displaying what items were bought by that user. The item number, description, opening bid, selling price, and if it’s for charity will show up. Along with the total amount owed if they bought multiple items. 
* Confirm Payment: Once this is clicked a window will pop up allowing a signature. The signature will be downloaded as an image onto the computer for documentation purposes. 
# Pay Out Money
* Select the seller drop menu. A table will show up below displaying the item number, description, opening bid, selling price, if it was for charity, and any additional fees. It will also display if the seller has been paid for the items. To confirm the payment, hit confirm payment. There will be a pop-up that allows a signature. The signature will be downloaded as an image onto the computer for documentation purposes. 
# Reports
* Number of Buyers: This will display the total number of buyers from the auction. 
* Number of Items: This will display the total number of items sold from the auction. 
* Average Sale Price: Will calculate the average sale price and display the information. 
* Money made: Will calculate all of the money made from the auction and display it. 
* Items for charity: This will display all of the items that were sold for charity. 


# Section III- Navigating the Website Functions- Admin Page
There are five tabs on the admin page that can be used. Clicking on each one of them will result in the following results. 
# Users
* Displays all of the information on the users from the database.  Including their ID number, first name, last name, email, phone number, paid for items bought, and paid for items sold. 
# Items
* Displays all of the information on the items from the database. Including Item number, name of seller, name of buyer, description, item condition, seller notes, opening bid, selling price, and if it was for charity. 
# Database
* Includes a button that will delete all the data from the databases. This is used in the case that the auction is completed and the data needs to be wiped for future use. A pop-up will display a warning message to make sure they want this action to be taken. This should only ever be pressed if the user is absolutely sure they want ALL of the data deleted.
# Deleted User
* Displays all of the users that have been deleted and gives an option to make them active again.
# Deleted Item
* Displays all of the Items that have been deleted and gives an option to make them active again.
