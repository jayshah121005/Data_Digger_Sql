
-- ==========================================
-- DATA DIGGER SQL PROJECT
-- ==========================================

CREATE DATABASE IF NOT EXISTS Data_Digger1;
USE Data_Digger1;

-- 1. CREATE TABLES

CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    Name VARCHAR(100),
    Email VARCHAR(100),
    Address VARCHAR(200)
);

CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE,
    TotalAmount DECIMAL(10,2),
    FOREIGN KEY (CustomerID)
    REFERENCES Customers(CustomerID)
    ON DELETE CASCADE
);

CREATE TABLE Products (
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(100),
    Price DECIMAL(10,2),
    Stock INT
);

CREATE TABLE OrderDetails (
    OrderDetailID INT PRIMARY KEY,
    OrderID INT,
    ProductID INT,
    Quantity INT,
    SubTotal DECIMAL(10,2),
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
    ON DELETE CASCADE,
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID)
);


-- 2. INSERT CUSTOMER DATA

INSERT INTO Customers VALUES
(1, 'Alice', 'alice@gmail.com', 'Surat'),
(2, 'Rahul', 'rahul@gmail.com', 'Ahmedabad'),
(3, 'Priya', 'priya@gmail.com', 'Mumbai'),
(4, 'Amit', 'amit@gmail.com', 'Delhi'),
(5, 'Jay', 'jay@gmail.com', 'Vadodara');


-- 3. INSERT ORDER DATA

INSERT INTO Orders VALUES
(101, 1, CURDATE() - INTERVAL 5 DAY, 2500),
(102, 2, CURDATE() - INTERVAL 10 DAY, 1500),
(103, 3, CURDATE() - INTERVAL 15 DAY, 3500),
(104, 4, CURDATE() - INTERVAL 40 DAY, 2000),
(105, 5, CURDATE() - INTERVAL 2 DAY, 3000);


-- 4. INSERT PRODUCT DATA

INSERT INTO Products VALUES
(201, 'Laptop', 50000, 10),
(202, 'Mouse', 800, 50),
(203, 'Keyboard', 1500, 30),
(204, 'Monitor', 12000, 15),
(205, 'Headphones', 2000, 20),
(206, 'Speaker', 1000, 0);


-- 5. INSERT ORDER DETAILS

INSERT INTO OrderDetails VALUES
(1, 101, 201, 1, 50000),
(2, 101, 202, 2, 1600),
(3, 102, 203, 1, 1500),
(4, 103, 204, 2, 24000),
(5, 103, 205, 3, 6000),
(6, 104, 202, 3, 2400),
(7, 105, 203, 2, 3000);


-- ==========================================
-- CUSTOMERS TABLE QUERIES
-- ==========================================

-- Insert sample customer
INSERT INTO Customers VALUES
(6, 'Neha', 'neha@gmail.com', 'Pune');

-- Retrieve all customers
SELECT * FROM Customers;

-- Update customer address
UPDATE Customers
SET Address = 'Bangalore'
WHERE CustomerID = 2;

-- Delete customer
DELETE FROM Customers
WHERE CustomerID = 5;

-- Display customers named Alice
SELECT *
FROM Customers
WHERE Name = 'Alice';


-- ==========================================
-- ORDERS TABLE QUERIES
-- ==========================================

-- Insert sample order
INSERT INTO Orders VALUES
(106, 1, CURDATE(), 4500);

-- Retrieve orders of a specific customer
SELECT *
FROM Orders
WHERE CustomerID = 1;

-- Update order amount
UPDATE Orders
SET TotalAmount = 4000
WHERE OrderID = 101;

-- Delete an order
DELETE FROM Orders
WHERE OrderID = 105;

-- Retrieve orders from last 30 days
SELECT *
FROM Orders
WHERE OrderDate >= CURDATE() - INTERVAL 30 DAY;

-- Highest, lowest and average order amount
SELECT
MAX(TotalAmount) AS Highest_Amount,
MIN(TotalAmount) AS Lowest_Amount,
AVG(TotalAmount) AS Average_Amount
FROM Orders;


-- ==========================================
-- PRODUCTS TABLE QUERIES
-- ==========================================

-- Insert sample product
INSERT INTO Products VALUES
(207, 'Webcam', 1800, 25);

-- Retrieve products in descending price order
SELECT *
FROM Products
ORDER BY Price DESC;

-- Update product price
UPDATE Products
SET Price = 55000
WHERE ProductID = 201;

-- Delete out-of-stock products
DELETE FROM Products
WHERE Stock = 0;

-- Products priced between 500 and 2000
SELECT *
FROM Products
WHERE Price BETWEEN 500 AND 2000;

-- Highest and lowest product price
SELECT
MAX(Price) AS Highest_Price,
MIN(Price) AS Lowest_Price
FROM Products;


-- ==========================================
-- ORDERDETAILS TABLE QUERIES
-- ==========================================

-- Insert sample order detail
INSERT INTO OrderDetails VALUES
(8, 106, 205, 2, 4000);

-- Retrieve details of a specific order
SELECT *
FROM OrderDetails
WHERE OrderID = 101;

-- Calculate total revenue
SELECT SUM(SubTotal) AS Total_Revenue
FROM OrderDetails;

-- Top 3 most ordered products
SELECT
p.ProductName,
SUM(od.Quantity) AS Total_Quantity
FROM OrderDetails od
JOIN Products p
ON od.ProductID = p.ProductID
GROUP BY p.ProductID, p.ProductName
ORDER BY Total_Quantity DESC
LIMIT 3;

-- Count how many times a product has been sold
SELECT
p.ProductName,
COUNT(od.OrderDetailID) AS Total_Times_Sold
FROM Products p
LEFT JOIN OrderDetails od
ON p.ProductID = od.ProductID
GROUP BY p.ProductID, p.ProductName;


-- ==========================================
-- END OF DATA DIGGER PROJECT
-- ==========================================
