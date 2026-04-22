# E-Commerce Database System

A fully normalized relational database system designed for an e-commerce business with integrated supply chain management. Built in SQL Server (T-SQL) as a term project demonstrating database design, normalization, and business intelligence reporting.

## Project Overview

This database supports end-to-end e-commerce operations including customer management, order processing, inventory tracking, supplier relationships, and manufacturing through bill-of-materials (BOM) planning. Designed to handle real-world business scenarios with state-specific tax calculations and multi-tier supply chain tracking.

## Database Architecture

### Core Entities

**Customer Management**
- Customer profiles with contact information
- Address validation with state-based shipping
- Active/inactive status tracking

**Product & Inventory**
- ProductCatalog: Finished goods available for sale
- RawMaterial: Manufacturing inputs with supplier links
- BOM (Bill of Materials): Product composition and assembly requirements
- Real-time quantity tracking for both finished goods and raw materials

**Order Processing**
- SalesOrder: Customer orders with status tracking (Pending, Shipped, Completed, Cancelled)
- OrderDetail: Line-item breakdown with pricing
- Multiple payment methods (Credit Card, PayPal, Bank Transfer)

**Supply Chain**
- Supplier management with multi-phone support
- SupplierPhone: Normalized phone storage (Office, Mobile, Fax)
- Raw material procurement tracking

**Tax & Shipping**
- StateFees: State-specific tax rates and shipping charges
- Automated fee calculation based on ship-to state

### Entity Relationships

```
Customer (1) ──< (M) SalesOrder (1) ──< (M) OrderDetail >── (1) ProductCatalog
                                                                      │
                                                                      │
                                                             (M) >── BOM ──< (M)
                                                                      │
                                                                      │
RawMaterial >── (1) Supplier (1) ──< (M) SupplierPhone    (1) ──< RawMaterial
```

**Key Features:**
- 3rd Normal Form (3NF) compliance
- Foreign key constraints for referential integrity
- Composite keys where appropriate (OrderDetail, SupplierPhone, BOM)
- Bit flags for soft-delete functionality (IsActive columns)

## Business Intelligence Views

The database includes pre-built views for common reporting scenarios:

**DemoCustomerOrderActivity**
- Customer order history with totals
- Useful for customer lifetime value analysis

**DemoExtendedPrice**
- Line-item revenue calculations
- Sales performance metrics

**DemoOrderSubtotal**
- Order-level revenue before tax/shipping
- Financial reporting foundation

**DemoTaxAndShipping**
- State-based fee calculations
- Shipping cost analysis

**DemoTotalSalesByMonth**
- Monthly revenue trends
- Time-series analysis for forecasting

**DemoTotalSalesBySize**
- Product size performance
- Inventory optimization insights

## Sample Queries

### Get all active orders with customer details
```sql
SELECT 
    o.OrderID,
    o.OrderDate,
    o.OrderStatus,
    c.FirstName + ' ' + c.LastName AS CustomerName,
    c.Email,
    o.ShipStateCode
FROM SalesOrder o
JOIN Customer c ON o.CustomerID = c.CustomerID
WHERE o.IsActive = 1
ORDER BY o.OrderDate DESC;
```

### Calculate total revenue by product
```sql
SELECT 
    p.ProductName,
    p.Size,
    SUM(od.Quantity) AS TotalUnitsSold,
    SUM(od.Quantity * od.UnitPrice) AS TotalRevenue
FROM OrderDetail od
JOIN ProductCatalog p ON od.ProductID = p.ProductID
JOIN SalesOrder o ON od.OrderID = o.OrderID
WHERE o.IsActive = 1
GROUP BY p.ProductName, p.Size
ORDER BY TotalRevenue DESC;
```

### Check raw material inventory levels
```sql
SELECT 
    rm.MaterialName,
    rm.QuantityOnHand,
    rm.UnitOfMeasure,
    s.SupplierName,
    CASE 
        WHEN rm.QuantityOnHand < 100 THEN 'Low Stock'
        WHEN rm.QuantityOnHand < 500 THEN 'Adequate'
        ELSE 'Well Stocked'
    END AS StockStatus
FROM RawMaterial rm
JOIN Supplier s ON rm.SupplierID = s.SupplierID
WHERE rm.IsActive = 1
ORDER BY rm.QuantityOnHand;
```

### Top customers by order value
```sql
SELECT TOP 10
    c.CustomerID,
    c.FirstName + ' ' + c.LastName AS CustomerName,
    COUNT(DISTINCT o.OrderID) AS TotalOrders,
    SUM(od.Quantity * od.UnitPrice) AS TotalSpent
FROM Customer c
JOIN SalesOrder o ON c.CustomerID = o.CustomerID
JOIN OrderDetail od ON o.OrderID = od.OrderID
WHERE o.IsActive = 1 AND c.IsActive = 1
GROUP BY c.CustomerID, c.FirstName, c.LastName
ORDER BY TotalSpent DESC;
```

## Database Setup

### Prerequisites
- SQL Server 2016 or later (Express Edition works fine)
- SQL Server Management Studio (SSMS)

### Installation

1. **Create the database:**
```sql
CREATE DATABASE ECommerceDB;
GO
USE ECommerceDB;
GO
```

2. **Run the schema script:**
   - Open `ecommerce_schema.sql` in SSMS
   - Execute the script to create all tables and load sample data
   - Verify by checking for 11 tables in Object Explorer

3. **Test the installation:**
```sql
-- Should return table count = 11
SELECT COUNT(*) AS TableCount 
FROM INFORMATION_SCHEMA.TABLES 
WHERE TABLE_TYPE = 'BASE TABLE';

-- Verify sample data exists
SELECT COUNT(*) AS CustomerCount FROM Customer;
SELECT COUNT(*) AS ProductCount FROM ProductCatalog;
```

## Technical Details

**Database:** SQL Server  
**Language:** T-SQL  
**Normalization:** 3rd Normal Form (3NF)  
**Tables:** 11 core entities  
**Views:** 6 reporting views  
**Data Types:** INT, DECIMAL(10,2), VARCHAR, NVARCHAR, BIT, DATE, CHAR  

**Design Principles:**
- Primary keys on all entities (auto-increment where appropriate)
- Foreign key constraints enforce referential integrity
- IsActive flags allow soft deletes instead of hard deletes
- Composite keys used where natural (OrderDetail, BOM, SupplierPhone)
- Normalized phone storage prevents data duplication

## Use Cases

This database schema supports:
- **Retail operations:** Order processing, inventory management, customer tracking
- **Supply chain management:** Raw material procurement, supplier relationships, BOM planning
- **Financial reporting:** Revenue analysis, tax calculations, shipping cost tracking
- **Business intelligence:** Customer segmentation, product performance, trend analysis

## Academic Context

Developed as a term project for **CIS 4301: Database Management Systems** demonstrating:
- Entity-relationship modeling
- Schema normalization techniques
- Complex query design
- View creation for reporting
- Real-world business logic implementation

## Future Enhancements

Potential extensions to this schema:
- Employee/warehouse management tables
- Shipping carrier integration
- Return/refund processing
- Inventory replenishment automation (triggers)
- Stored procedures for common transactions
- Audit logging tables

## Author

**Clayton Hagood**  
Portfolio: [github.com/chagood1](https://github.com/chagood1)
