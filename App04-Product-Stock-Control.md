# App04: Product Stock Control
## Description
The applications is used to keep track of the quantity of a set of products that are bought and sold.  
Each product must contain a name, and id and the quantity currently in stock.
## Requirements
The application must simulate the following features
1. **Add** any number of new products to a stock list
2. Accept **delivery** a various quantities of existing products
3. **Sell** products from stock
4. **Rename** a product from the stock list based on ID
5. **Remove** a product from the stock list based on ID
6. **Print** a list of all products and their stock levels   
7. **Search** for products based on part of the product name

The program must use an **ArrayList<Product>** so that there is no limit to how many products can be added to stock.
There must also be a class (StockDemo) whose sole purpose is to demonstrate that the application can meet these requirements.  
For testing purposes at add, deliver and sell least 10 products in the stock list.
## Testing
You must create a StockManager object that can be called stock, or manager.  Then create a StockDemo object called demo and pass it the stock object as shown below
### Passing stock to the demo object
![Passing stock to the demo](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/StockDemo.jpg)
### Printing all the stock
![Printing All Projects](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/StockDemoTests.jpg)
## Design
![Class Diagram](https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app04-products/StockManagement.jpg)
## UML Design
![UML Diagram](https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app04-products/UML-Diagram.JPG)
## Testing
<em>https://github.com/andreicruceru95/AndreiCruceru-BlueJ/blob/master/app04-products/product_testing.txt</em>
## Evaluation
<em>To be added by the student</em>