# App05: Product Stock Application (with console based UI)
*Students need to take a copy of this wiki page for their documentation, See [Wiki Documentation](https://github.com/BNU-CO452/BlueJ-Apps/wiki/CO452-Wiki-Documentation) which has a link to a video demonstration*
## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the Stock Manager which contained a list of products that were being stocked and sold.

This application uses the **StockManager** and **Product** classes from App04 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.


![Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/appo5-classes.jpg)

## Requirements
### Feature Stage 1 - User Output   
The application should be a standard Java Application with a **Program** class and a main() method which can be used without creating a Program object.
The main() method in the Program class should create a **StockApp** which can print out a simple heading with the name of the application and the author name (you).  It should look something like what is shown below   

![Program Heading](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/ProgramHeading.jpg)   
Most methods accesses by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the use that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.
### Features Stage 2 - User Menu
The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** a new Product to stock list
2. **Print** all the products in stock
3. **Quit** the application
### Features Stage 3 - Additional Features
Once the basic menu is working then extend the menu to offer the following additional features.  You may want to use the **StockDemo** class to add more products to the stock to make testing easier.
1. **Remove** a product from stock list
2. **Deliver** a quantity of product
3. **Sell** a quantity of product
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low
7. **Re-Stock** Re-stock all the low stock items up to a set minimum level
8. **Quit** the application
## Program Design

<strong> Program Design</strong>
![Class Diagram](https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app05-stock/.jpg/app05.jpg)

<strong> Use Case Diagram</strong>
![UML: Use Case Diagram](https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app05-stock/.jpg/UML%20case%20Diagram.jpg)

<strong> Class Diagram</strong>
![UML: Class Diagram](https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app05-stock/.jpg/Top-Level%20Package-full.png)   

<h2><strong>Testing</strong></h2>

### Black Box Testing (10 marks)
*The student complete the following black box tests*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | id = auto,<br/> Name = "Samsung Galaxy Ultra" | Product added | Success | |
| 02 | Add Product | id = 123,<br/> Name = "Samsung Galaxy S20" | Product added| Success | |
| 03 | Add Product | id = auto,<br/> Name = "Apple iPhone 11" | Product added | Success  | |> > 
| 04 | Add Product | id = 114,<br/> Name = "Apple iPhone 12" | Product added | Success  | |
| 05 | Add Product | id = abc,<br/> Name = "Motorola G9 Plus" | Error Message | Not a number | |
| 06 | Add Product<br/>(duplicate ID) | id = 21,<br/> name = "Google Pixel 5" | Error Message | id already used | |
| 07 | Add Product<br/>(blank name) | id = 116,<br/> name = "" | Error Message | Cannot leave blank | |
| 08 | Remove Product | id = 21| Product removed | Success  | |
| 09 | Remove Product<br/>(invalid ID) | id = 203| Error Message | Product doesn't exist | |
| 10 | Print All Products | Print stock | All products listed | Success  | |
| 11 | Deliver Product | id = 22,<br/> amount = 8 | quantity = 8 | Success | |
| 12 | Deliver Product<br/>(-ve amount) | id = 112,<br/>amount = -4 | Error Message | Attempt to restock with a non positive number | |
| 13 | Sell Product | id = 22,<br/> amount = 2 | quantity = 6 | Sold products | |   
| 14 | Sell Product<br/>(> stock) | id = 23,<br/> amount = 10 | quantity = 0 | Sold remaining stock| |   
| 15 | Sell Product<br/>(-ve quantity) | id = 24,<br/> quantity = -2 | Error Message | Cannot use a negative number | |   
| 16 | Search Product | name = "Sams" | 2 Product Listed | 2 Product Listed | |
| 17 | Search Product | id= 26 | Product 26 Listed | Product 26 Listed | |
| 18 | Search Product | id = 112 | Error message | Product not found! | |
| 19 | Low Stock | amount = 5 | 6 Products Listed | 6 Products listed | |
| 20 | Re-stock | automatic process | Low stock products re-stocked | Success | |
| 21 | Add Product to cart | id = 25 <br/> amount = 3 | Product added | Success | |
| 22 | Add Product to cart | id = 25 <br/> amount = 13 | Error message | Not enough in stock | |
| 23 | Add Product to cart | id = 215 <br/> amount = 3 | Error message | Product doesn't exist| |
| 24 | Remove Product from cart | id = 25 | Product removed | Success | |
| 25 | Remove Product from cart | id = 215 | Error message | Product not in cart | |
| 26 | Sort Products | By name | Products sorted | Success | |
| 27 | Sort Products | By id| Products sorted | Success | |
| 28 | Sort Products | By quantity| Products sorted | Success | |





<h2><strong>Testing Files</strong> </h2>  

[Test Add Product](https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app05-stock/testing/add-method.txt)<br>
[Test Rename Product](https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app05-stock/testing/rename.txt)<br>
[Test Remove Product](https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app05-stock/testing/remove.txt)<br>
[Test Deliver Product](https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app05-stock/testing/deliver.txt)<br>
[Test Sell Product](https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app05-stock/testing/sell.txt)<br>
[Test Print Low Products](https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app05-stock/testing/print-low.txt)<br>
[Test Re-Stock Products](https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app05-stock/testing/re-stock.txt)<br>
[Test Check Quantity Product](https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app05-stock/testing/check-quantity.txt)<br>
[Test Print and Sort Products](https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app05-stock/testing/print-and-sort-all-products.txt)<br>
[Test Basket ](https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app05-stock/testing/basket-functions.txt)<br>
[Test Search Functions](https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app05-stock/testing/search-functions.txt)<br>


## Evaluation (10  Marks)

<h2><strong>Five Improvements:</strong></h2>
<ol>
<li>Add <strong>prices</strong> to each product</li>
<li>Create an <strong>Invoice</strong> class, that will calculate the price, VAT and total price for each order. <strong>Round</strong> the total price to two decimals. Invoice No. will be a <strong>random</strong> six figures number.</li>
<li>Create a <strong>Customers</strong> class representing a <strong>list</strong> of customer names that buy products</li>
<li>Create a <strong>Purchase History</strong> class which contains a <strong>Hash Map</strong> of objects of Invoices and customers. Each Invoice can be attributed to a customer as key-value.</li>
<li>Create a <strong>Supplier</strong> class that will contain a <strong>Hash Map</strong> of Supplier names and <strong>products</strong>. Whenever we deliver a product, the Supplier will send an invoice. Whenever we add a product to our stock, we must provide a supplier name, and add both to the Hash Map.</li>
</ol>



