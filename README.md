# -Database-Management-System-PLP-Complete
Database Design. Week 8 Assignment Final Project PLP

-- Quiz 1

CREATE DATABASE ECommerceStore;

- Quiz 2

 USE ECommerceStore;

 -- Quiz 3

 USE ECommerceStore;
 CREATE TABLE Customers (
  CustomerID INT AUTO_INCREMENT,
  FirstName VARCHAR(50) NOT NULL,
  LastName VARCHAR(50) NOT NULL,
  Email VARCHAR(100) UNIQUE NOT NULL,
  Address VARCHAR(255) NOT NULL,
  City VARCHAR(100) NOT NULL,
  State VARCHAR(100) NOT NULL,
  Country VARCHAR(100) NOT NULL,
  PostalCode VARCHAR(20) NOT NULL,
  Phone VARCHAR(20) NOT NULL,
  PRIMARY KEY (CustomerID)
);

 -- Quiz 4

 USE ECommerceStore;
CREATE TABLE Categories (
  CategoryID INT AUTO_INCREMENT,
  CategoryName VARCHAR(100) NOT NULL,
  Description VARCHAR(255),
  PRIMARY KEY (CategoryID)
);

 -- Quiz 5

 USE ECommerceStore;
CREATE TABLE Products (
  ProductID INT AUTO_INCREMENT,
  ProductName VARCHAR(255) NOT NULL,
  Description VARCHAR(255),
  Price DECIMAL(10, 2) NOT NULL,
  StockQuantity INT NOT NULL,
  PRIMARY KEY (ProductID)
);

 -- Quiz 6

 USE ECommerceStore;
CREATE TABLE ProductCategories (
  ProductID INT NOT NULL,
  CategoryID INT NOT NULL,
  PRIMARY KEY (ProductID, CategoryID),
  FOREIGN KEY (ProductID) REFERENCES Products(ProductID),
  FOREIGN KEY (CategoryID) REFERENCES Categories(CategoryID)
);

 -- Quiz 7

 USE ECommerceStore;
CREATE TABLE Orders (
  OrderID INT AUTO_INCREMENT,
  CustomerID INT NOT NULL,
  OrderDate DATE NOT NULL,
  TotalCost DECIMAL(10, 2) NOT NULL,
  Status VARCHAR(50) NOT NULL,
  PRIMARY KEY (OrderID),
  FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);
 -- Quiz 8

 USE ECommerceStore;
CREATE TABLE OrderItems (
  OrderID INT NOT NULL,
  ProductID INT NOT NULL,
  Quantity INT NOT NULL,
  UnitPrice DECIMAL(10, 2) NOT NULL,
  PRIMARY KEY (OrderID, ProductID),
  FOREIGN KEY (OrderID) REFERENCES Orders(OrderID),
  FOREIGN KEY (ProductID) REFERENCES Products(ProductID)
);
 -- Quiz 9

 USE ECommerceStore;
CREATE TABLE Payments (
  PaymentID INT AUTO_INCREMENT,
  OrderID INT NOT NULL,
  PaymentMethod VARCHAR(100) NOT NULL,
  PaymentDate DATE NOT NULL,
  Amount DECIMAL(10, 2) NOT NULL,
  PRIMARY KEY (PaymentID),
  FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
);
 
