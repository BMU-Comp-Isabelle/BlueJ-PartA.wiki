## Hi Nick - In case you haven't seen my email yet, I wanted to ask for a little more time on this Application as it's taken me a while to get it to where it is (functional but without enough validation and my search/query function is not working). Whilst I have uploaded my UML, I haven't done the product testing nor the paradigm. I am writing this on 02/04/2021 and would love to get a chance to complete it properly (I hope you know this isn't out of laziness but it takes me a long time to wrap my head around Java). If possible can I extend the full submission to 06/04/2021. Thanks

# App05: Product Stock Application (with console based UI)
*Students need to take a copy of this wiki page for their documentation, See [Wiki Documentation](https://github.com/NicholasDay1992/BNU-CO452-S2-BlueJ-Apps/wiki/CO452-Wiki-Documentation) which has a link to a video demonstration*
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
Most methods accesses by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the user that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.
### Features Stage 2 - User Menu
The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** a new Product to stock list
2. **Print** all the products in stock
3. **Quit** the application
### Features Stage 3 - Additional Features
Once the basic menu is working then extend the menu to offer the following additional features.  You may want to use the **StockDemo** class to add more products to the stock to make testing easier.
1. **Remove** a product from stock list
2. **Deliver** a quantity of product (between 1 and 100)
3. **Sell** a quantity of product (between 1 and 100)
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low (between 1 and 5)
7. **Re-Stock** Re-stock all the low stock items up to a set minimum level (between 1 and 10)
8. **Quit** the application     

## Program Design
### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/BMU-Comp-Isabelle/BlueJ-PartA/blob/1db7473638f84ab2552e6747bcaf1aa0a1c71ce7/app05-stock/Screenshot%202021-04-02%20at%2010.30.44.png)

### UML: Class Diagram (10 marks)
#### Visual Paradigm
Visual Paradigm is a full CASE (Computer Aided Software Engineering) tool that can generate code from diagrams and diagrams from code.  Only the Standard Edition and above can create a class diagram from java code.  So you can use that by downloading and installing the 1 month free trial edition or use the Enterprise Edition from BucksAnywhere.   

Please watch this video [How to Create Class and Use Case Diagrams using Visual Paradigm](https://www.youtube.com/watch?v=_eiKjYQ99ZM&feature=youtu.be&ab_channel=DerekPeacock)

*The student must replace this UML diagram with their own class diagram!*

![UML: Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Class%20Diagram1.jpg)   
## Testing

### Black Box Testing (10 marks)
*The student must complete the following black box tests.  The actual product name and id can be changed*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | id = 111,<br/> Name = "Samsung Galaxy S10" | Product added | Product Added | |
| 02 | Add Product | id = 112,<br/> Name = "Samsung Galaxy S20" | Product added |  | |
| 03 | Add Product | id = 113,<br/> Name = "Apple iPhone 11" | Product added |  | |
| 04 | Add Product | id = 114,<br/> Name = "Apple iPhone 12" | Product added |  | |
| 05 | Add Product | id = 115,<br/> Name = "Motorola G9 Plus" | Product added |  | |
| 06 | Add Product<br/>(duplicate ID) | id = 103,<br/> name = "New Product" | Error Message |  |  |
| 07 | Add Product<br/>(blank name) | id = 116,<br/> name = "" | Error Message |  | |
| 08 | Remove Product | id = 113| Product removed |  | |
| 09 | Remove Product<br/>(invalid ID) | id = 203| Error Message |  | |
| 10 | Print All Products | Print Chosen | 4 products listed |  | |
| 11 | Deliver Product | id = 112,<br/> amount = 8 | quantity = 8 |  | |
| 12 | Deliver Product<br/>(-ve amount) | id = 112,<br/>amount = -4 | Error Message |  | |
| 13 | Sell Product | id = 112,<br/> amount = 2 | quantity = 6 |  | |   
| 14 | Sell Product<br/>(> stock) | id = 112,<br/> amount = 10 | quantity = 0 |  | |   
| 15 | Sell Product<br/>(-ve quantity) | id = 112,<br/> quantity = -2 | Error Message |  | |   
| 16 | Search Product | name = "Samsung" | 1 Product Listed |  | |
| 17 | Low Stock | amount = 2 | 3 Products Listed |  | |
| 17 | Rename Product<br/>(blank name) | id = 114 | Error message |  | |
| 17 | Rename Product | id = 114<br/>Apple iPhone X | Product renamed |  | |

*The student must provide a link to a text file recording (or recordings) of this testing from a terminal window*   

[Tests 1 to 7.txt]()   
[Tests 8 to 17.txt]()   

## Evaluation (10  Marks)
*Imagine that Amazon were considering switching to use your java application, name the 5 most important features that you would need to add in order for it to be useable to Amazon*
* Feature 1
* Feature 2
* Feature 3
* Feature 4
* Feature 5


