# Wikis for Metro Inventory | Klei Jahaj  

***  

## March | First week  

* Recoding the API that retrieves the stock from database. Coding the model `show-stock.php` and the controller `show-stock.js`
* Fixing the Edit Quantity button to add and delete stock from existing stock (instance: 10 stock existing, if we insert 3 stock it goes to 13)  

## March | Second week  

* Fixing `show-stock.js` as I was encountering weird behavior when editing the values of the stock items. 
* Fixing the delete button.  

## April | First week  

* Solved an issue where the database had datatype: ENUM(IT, SERVICE) and the API was posting 'Service' which was not recognizable and was causing a lot of trouble in the display of stock items.
* ADDED: Log-out button, sends you to the log-in page and also destroys the session.  

## April | Second week

* NEW: Inserting stock no longer pops an alert either telling you that the data was inserted successfully or it failed. Now it is part of the UI. With minor changes in **Control** files (JS) now it is displayed under data insertion.
* Fixed bug where tickets sometimes were not able to be deleted.  

## April | Third week  

* Adding **`config.php`** which is a file outside the project root. This is a good safety measure as in the config file are all passwords for the database, all server credentials as well as the default log-in page. By being outside the document root it would be safer as the project itself holds no sensitive information. (**Project can NOT run without this file**)  

## April | Fourth week  

* Updated Dashboard to display LOGS (Only available for HR)
* Minor bug fixes an visual bugs.  

## May | First week  

* NEW: Tickets now are displayed in the Dashboard. Three latest tickets will be available for HR, IT, SERVICE to see immediately and take actions as soon as they log in the system.
* NEW: Dashboard now shows total stock too.  

## May | Second week  

* Deleting stock is no longer an Alert. It shows underneath the stock table.
* Last touches, ready for presentation.