# SQL Sales & Order Performance Analysis
# SQL analysis of sales, orders, products, customers, employees and shipping performance using the Northwind dataset.


# 1. Project Overview

This project analyses sales and order data using SQL Server and a Northwind-style relational database.

# Business Objectives

The analysis focuses on:

Sales revenue

Product performance

Category performance

Customer analysis

Employee performance

Monthly sales trends

Shipping performance

Late deliveries



# 2. Database Tables

The database contains the following tables:

Customers

Orders

OrderDetails

Products

Categories

Employees

Shippers

CREATE TABLE Customers(
customerID VARCHAR(10) PRIMARY KEY,
companyName VARCHAR(100),
contactTittle VARCHAR(100),
city VARCHAR(50),
country VARCHAR(50)
);

CREATE TABLE Categories(
categoryID INT PRIMARY KEY,
categoryName VARCHAR(100),
description VARCHAR(255)
);

CREATE TABLE Products(
productID INT PRIMARY KEY,
productName VARCHAR(100),
quantityPerUnit VARCHAR(100),
unitPrice DECIMAL(10,2),
discontinued INT,
categoryID int
);

CREATE TABLE Employees(
employeeID INT PRIMARY KEY,
employName VARCHAR(100),
tittle VARCHAR(50),
city VARCHAR(50),
country VARCHAR(50),
reportTo INT NULL
);

CREATE TABLE Shippers(
shipperID INT PRIMARY KEY,
companyName VARCHAR(100)
);


CREATE TABLE Orders(
orderID INT PRIMARY KEY,
customerID VARCHAR(10),
employeeID INT,
orderDate DATE,
requiredDate DATE,
shipperDate DATE,
shipperID INT,
freight DECIMAL(10,2)
);


CREATE TABLE OrderDetails(
categoriesorderID INT,
productID INT,
unitPrice DECIMAL(10,2),
quantity INT,
discount DECIMAL(10,4),

PRIMARY KEY(orderID, ProductID)
);



# 3. Data Validation

Check number of records

SELECT COUNT(*) AS CustomerCount
FROM Customers;

SELECT COUNT(*) AS OrderCount
FROM Orders;

SELECT COUNT(*) AS ProductCount
FROM Products;

SELECT COUNT(*) AS OrderDetailCount
FROM OrderDetails;

SELECT COUNT(*) AS CategoryCount
FROM Categories;

SELECT COUNT(*) AS EmployeeCount
FROM Employees;

SELECT COUNT(*) AS ShipperCount
FROM Shippers;

# 4. Basic SQL Analysis

4.1 View Customers

SELECT *
FROM Customers;

4.2 Customers by Country

SELECT
    country,
    COUNT(*) AS NumberOfCustomers
FROM Customers
GROUP BY country
ORDER BY NumberOfCustomers DESC;

4.3 Products Above a Certain Price

SELECT
    productName,
    unitPrice
FROM Products
WHERE unitPrice > 50
ORDER BY unitPrice DESC;

# 4. Most Expensive Products

SELECT
    productName,
    unitPrice
FROM Products
ORDER BY unitPrice DESC;

# 5. Sales Analysis

5.1 Calculate Revenue per Order Line

SELECT
    orderID,
    productID,
    unitPrice,
    quantity,
    discount,

    unitPrice * quantity AS GrossSales,

    unitPrice * quantity * (1 - discount) AS NetSales

FROM OrderDetails;

5.2 Total Sales

SELECT
    SUM(
        unitPrice * quantity * (1 - discount)
    ) AS TotalSales
FROM OrderDetails;

5.3 Average Order Line Value

SELECT
    AVG(
        unitPrice * quantity * (1 - discount)
    ) AS AverageOrderLineValue
FROM OrderDetails;

# 6. Product Performance

6.1 Sales by Product

SELECT
    p.productName,

    SUM(
        od.unitPrice * od.quantity * (1 - od.discount)
    ) AS TotalSales

FROM OrderDetails od

JOIN Products p
    ON od.productID = p.productID

GROUP BY
    p.productName

ORDER BY
    TotalSales DESC;

6.2 Top 10 Products

SELECT TOP 10
    p.productName,

    SUM(
        od.unitPrice * od.quantity * (1 - od.discount)
    ) AS TotalSales

FROM OrderDetails od

JOIN Products p
    ON od.productID = p.productID

GROUP BY
    p.productName

ORDER BY
    TotalSales DESC;

# 7. Category Analysis

Sales by Category

SELECT
    c.categoryName,

    SUM(
        od.unitPrice * od.quantity * (1 - od.discount)
    ) AS TotalSales

FROM OrderDetails od

JOIN Products p
    ON od.productID = p.productID

JOIN Categories c
    ON p.categoryID = c.categoryID

GROUP BY
    c.categoryName

ORDER BY
    TotalSales DESC;

# 8. Customer Analysis

8.1 Sales by Country

SELECT
    c.country,

    SUM(
        od.unitPrice * od.quantity * (1 - od.discount)
    ) AS TotalSales

FROM Orders o

JOIN Customers c
    ON o.customerID = c.customerID

JOIN OrderDetails od
    ON o.orderID = od.orderID

GROUP BY
    c.country

ORDER BY
    TotalSales DESC;

8.2 Number of Orders by Country

SELECT
    c.country,

    COUNT(DISTINCT o.orderID) AS NumberOfOrders

FROM Orders o

JOIN Customers c
    ON o.customerID = c.customerID

GROUP BY
    c.country

ORDER BY
    NumberOfOrders DESC;

8.3 Top Customers by Revenue

SELECT TOP 10
    c.companyName,

    SUM(
        od.unitPrice * od.quantity * (1 - od.discount)
    ) AS TotalSales

FROM Orders o

JOIN Customers c
    ON o.customerID = c.customerID

JOIN OrderDetails od
    ON o.orderID = od.orderID

GROUP BY
    c.companyName

ORDER BY
    TotalSales DESC;

# 9. Employee Performance

Sales by Employee

SELECT
    e.employeeName,

    COUNT(DISTINCT o.orderID) AS NumberOfOrders,

    SUM(
        od.unitPrice * od.quantity * (1 - od.discount)
    ) AS TotalSales

FROM Orders o

JOIN Employees e
    ON o.employeeID = e.employeeID

JOIN OrderDetails od
    ON o.orderID = od.orderID

GROUP BY
    e.employeeName

ORDER BY
    TotalSales DESC;

# 10. Monthly Sales Trend

SELECT
    YEAR(o.orderDate) AS SalesYear,
    MONTH(o.orderDate) AS SalesMonth,

    SUM(
        od.unitPrice * od.quantity * (1 - od.discount)
    ) AS TotalSales

FROM Orders o

JOIN OrderDetails od
    ON o.orderID = od.orderID

GROUP BY
    YEAR(o.orderDate),
    MONTH(o.orderDate)

ORDER BY
    SalesYear,
    SalesMonth;

# 11. Shipping Analysis

Orders by Shipper

SELECT
    s.companyName AS Shipper,

    COUNT(o.orderID) AS NumberOfOrders

FROM Orders o

JOIN Shippers s
    ON o.shipperID = s.shipperID

GROUP BY
    s.companyName

ORDER BY
    NumberOfOrders DESC;

# 12. Late Delivery Analysis

Number of Late Orders

SELECT
    COUNT(*) AS LateOrders

FROM Orders

WHERE shippedDate > requiredDate;

Late Delivery Percentage

SELECT
    CAST(
        100.0 *
        SUM(
            CASE
                WHEN shippedDate > requiredDate THEN 1
                ELSE 0
            END
        )
        / COUNT(*)
        AS DECIMAL(5,2)
    ) AS LateDeliveryPercentage

FROM Orders;

# 13. CASE Statement

Categorise Orders by Delivery Status

SELECT
    orderID,
    orderDate,
    requiredDate,
    shippedDate,

    CASE
        WHEN shippedDate IS NULL THEN 'Not Shipped'

        WHEN shippedDate <= requiredDate
            THEN 'On Time'

        ELSE 'Late'

    END AS DeliveryStatus

FROM Orders;

# 14. Subquery

Products Above Average Price

SELECT
    productName,
    unitPrice

FROM Products

WHERE unitPrice >
(
    SELECT AVG(unitPrice)
    FROM Products
)

ORDER BY unitPrice DESC;

# What is happening?

# The inner query:

SELECT AVG(unitPrice)
FROM Products

calculates the average product price.

The outer query then finds products where:

Product price > Average product price

# 15. CTE — Common Table Expression

Product Sales Using a CTE

WITH ProductSales AS
(
    SELECT
        p.productID,
        p.productName,

        SUM(
            od.unitPrice * od.quantity * (1 - od.discount)
        ) AS TotalSales

    FROM OrderDetails od

    JOIN Products p
        ON od.productID = p.productID

    GROUP BY
        p.productID,
        p.productName
)

SELECT
    productName,
    TotalSales

FROM ProductSales

ORDER BY TotalSales DESC;


# 16. Final Business Questions

This project answers:

Business Question

SQL Technique

What are total sales?

SUM()

Which products sell the most?

JOIN, GROUP BY, SUM()

Which categories generate the most revenue?

Multiple JOINs

Which countries generate the most sales?

JOIN, GROUP BY

Who are the top customers?

Aggregation + TOP

Which employees generate the most sales?

Multiple JOINs

What is the monthly sales trend?

YEAR(), MONTH(), GROUP BY

What percentage of orders are late?

CASE, SUM(), COUNT()

Which products are above average price?

Subquery


# 17 Skills Demonstrated

# SQL Fundamentals

SELECT

WHERE

ORDER BY

DISTINCT

TOP

COUNT

SUM

AVG

CAST

# SQL Aggregation

GROUP BY

HAVING

Aggregate functions

KPI calculations

# SQL Joins

INNER JOIN

Multiple-table joins

Relational data analysis

# Conditional Logic

CASE

Conditional calculations


# Advanced SQL

Subqueries

Common Table Expressions (CTEs)


# Data Analysis

Revenue analysis

Product performance

Category performance

Customer analysis

Employee performance

Sales trends

Shipping performance

Late-delivery analysis

# 18. Tools

MYSQL

GitHub

Northwind-style relational dataset

# 19. Project Outcome

The project demonstrates how SQL can be used to transform relational business data into meaningful business insights.

The analysis combines data from customers, orders, products, categories, employees and shippers to evaluate sales performance and operational KPIs.
