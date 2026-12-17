# -MySQL-Assessment_Nymika
E-Commerce Customer Churn Analysis
USE ecomm;

-- MySQL Workbench blocks some UPDATE/DELETE statements in safe mode
SET SQL_SAFE_UPDATES = 0;

/* =====================================================================
   1. DATA CLEANING
   ===================================================================== */

-- 1.1 Impute the mean (rounded to the nearest integer)
SELECT ROUND(AVG(WarehouseToHome)),
       ROUND(AVG(HourSpendOnApp)),
       ROUND(AVG(OrderAmountHikeFromlastYear)),
       ROUND(AVG(DaySinceLastOrder))
  INTO @avg_distance, @avg_hours, @avg_hike, @avg_days
  FROM customer_churn;

UPDATE customer_churn SET WarehouseToHome = @avg_distance WHERE WarehouseToHome IS NULL;
UPDATE customer_churn SET HourSpendOnApp = @avg_hours WHERE HourSpendOnApp IS NULL;
UPDATE customer_churn SET OrderAmountHikeFromlastYear = @avg_hike WHERE OrderAmountHikeFromlastYear IS NULL;
UPDATE customer_churn SET DaySinceLastOrder = @avg_days WHERE DaySinceLastOrder IS NULL;

-- 1.2 Impute the mode
SET @mode_tenure = (SELECT Tenure FROM customer_churn WHERE Tenure IS NOT NULL
                    GROUP BY Tenure ORDER BY COUNT(*) DESC LIMIT 1);
SET @mode_coupon = (SELECT CouponUsed FROM customer_churn WHERE CouponUsed IS NOT NULL
                    GROUP BY CouponUsed ORDER BY COUNT(*) DESC LIMIT 1);
SET @mode_orders = (SELECT OrderCount FROM customer_churn WHERE OrderCount IS NOT NULL
                    GROUP BY OrderCount ORDER BY COUNT(*) DESC LIMIT 1);

UPDATE customer_churn SET Tenure = @mode_tenure WHERE Tenure IS NULL;
UPDATE customer_churn SET CouponUsed = @mode_coupon WHERE CouponUsed IS NULL;
UPDATE customer_churn SET OrderCount = @mode_orders WHERE OrderCount IS NULL;

-- 1.3 Remove outliers
DELETE FROM customer_churn WHERE WarehouseToHome > 100;

-- 1.4 Fix inconsistent values
UPDATE customer_churn SET PreferredLoginDevice = 'Mobile Phone' WHERE PreferredLoginDevice = 'Phone';
UPDATE customer_churn SET PreferedOrderCat = 'Mobile Phone' WHERE PreferedOrderCat = 'Mobile';
UPDATE customer_churn SET PreferredPaymentMode = 'Cash on Delivery' WHERE PreferredPaymentMode = 'COD';
UPDATE customer_churn SET PreferredPaymentMode = 'Credit Card' WHERE PreferredPaymentMode = 'CC';

/* =====================================================================
   2. DATA TRANSFORMATION
   ===================================================================== */

-- 2.1 Rename columns
ALTER TABLE customer_churn
    CHANGE COLUMN PreferedOrderCat PreferredOrderCat VARCHAR(20),
    CHANGE COLUMN HourSpendOnApp HoursSpentOnApp INT;

-- 2.2 Create new columns
ALTER TABLE customer_churn
    ADD COLUMN ComplaintReceived VARCHAR(3),
    ADD COLUMN ChurnStatus VARCHAR(10);

UPDATE customer_churn
   SET ComplaintReceived = IF(Complain = 1, 'Yes', 'No'),
       ChurnStatus = IF(Churn = 1, 'Churned', 'Active');

-- 2.3 Drop the old columns
ALTER TABLE customer_churn
    DROP COLUMN Churn,
    DROP COLUMN Complain;

/* =====================================================================
   3. DATA EXPLORATION AND ANALYSIS
   ===================================================================== */

-- Q1. Count of churned and active customers
SELECT ChurnStatus, COUNT(*) AS CustomerCount
  FROM customer_churn
 GROUP BY ChurnStatus;

-- Q2. Average tenure and total cashback of churned customers
SELECT ROUND(AVG(Tenure), 2) AS AvgTenure, SUM(CashbackAmount) AS TotalCashback
  FROM customer_churn
 WHERE ChurnStatus = 'Churned';

-- Q3. Percentage of churned customers who complained
SELECT ROUND(100 * SUM(ComplaintReceived = 'Yes') / COUNT(*), 2) AS PctChurnedWhoComplained
  FROM customer_churn
 WHERE ChurnStatus = 'Churned';

-- Q4. City tier with most churned customers preferring Laptop & Accessory
SELECT CityTier, COUNT(*) AS ChurnedCustomers
  FROM customer_churn
 WHERE ChurnStatus = 'Churned' AND PreferredOrderCat = 'Laptop & Accessory'
 GROUP BY CityTier
 ORDER BY ChurnedCustomers DESC
 LIMIT 1;

-- Q5. Most preferred payment mode among active customers
SELECT PreferredPaymentMode, COUNT(*) AS CustomerCount
  FROM customer_churn
 WHERE ChurnStatus = 'Active'
 GROUP BY PreferredPaymentMode
 ORDER BY CustomerCount DESC
 LIMIT 1;

-- Q6. Total order amount hike for single customers who prefer mobile phones
SELECT SUM(OrderAmountHikeFromlastYear) AS TotalOrderAmountHike
  FROM customer_churn
 WHERE MaritalStatus = 'Single' AND PreferredOrderCat = 'Mobile Phone';

-- Q7. Average number of devices registered by UPI users
SELECT ROUND(AVG(NumberOfDeviceRegistered), 2) AS AvgDevices
  FROM customer_churn
 WHERE PreferredPaymentMode = 'UPI';

-- Q8. City tier with the most customers
SELECT CityTier, COUNT(*) AS CustomerCount
  FROM customer_churn
 GROUP BY CityTier
 ORDER BY CustomerCount DESC
 LIMIT 1;

-- Q9. Gender that used the most coupons
SELECT Gender, SUM(CouponUsed) AS TotalCoupons
  FROM customer_churn
 GROUP BY Gender
 ORDER BY TotalCoupons DESC
 LIMIT 1;

-- Q10. Customers and maximum hours on the app per order category
SELECT PreferredOrderCat,
       COUNT(*) AS CustomerCount,
       MAX(HoursSpentOnApp) AS MaxHoursSpent
  FROM customer_churn
 GROUP BY PreferredOrderCat;

-- Q11. Total order count: credit card users with the maximum satisfaction score
SELECT SUM(OrderCount) AS TotalOrderCount
  FROM customer_churn
 WHERE PreferredPaymentMode = 'Credit Card'
   AND SatisfactionScore = (SELECT MAX(SatisfactionScore) FROM customer_churn);

-- Q12. Average satisfaction score of customers who complained
SELECT ROUND(AVG(SatisfactionScore), 2) AS AvgSatisfaction
  FROM customer_churn
 WHERE ComplaintReceived = 'Yes';

-- Q13. Order categories among customers who used more than 5 coupons
SELECT DISTINCT PreferredOrderCat
  FROM customer_churn
 WHERE CouponUsed > 5;

-- Q14. Top 3 order categories by average cashback
SELECT PreferredOrderCat, ROUND(AVG(CashbackAmount), 2) AS AvgCashback
  FROM customer_churn
 GROUP BY PreferredOrderCat
 ORDER BY AVG(CashbackAmount) DESC
 LIMIT 3;

-- Q15. Payment modes with average tenure of 10 months and more than 500 orders
--      (average tenure is rounded to whole months)
SELECT PreferredPaymentMode,
       ROUND(AVG(Tenure), 2) AS AvgTenure,
       SUM(OrderCount) AS TotalOrders
  FROM customer_churn
 GROUP BY PreferredPaymentMode
HAVING ROUND(AVG(Tenure)) = 10 AND SUM(OrderCount) > 500;

-- Q16. Churn status breakdown by distance from warehouse to home
SELECT CASE
           WHEN WarehouseToHome <= 5  THEN 'Very Close Distance'
           WHEN WarehouseToHome <= 10 THEN 'Close Distance'
           WHEN WarehouseToHome <= 15 THEN 'Moderate Distance'
           ELSE 'Far Distance'
       END AS DistanceCategory,
       ChurnStatus,
       COUNT(*) AS CustomerCount
  FROM customer_churn
 GROUP BY DistanceCategory, ChurnStatus
 ORDER BY MIN(WarehouseToHome), ChurnStatus;

-- Q17. Order details: married, City Tier 1, above-average order count
SELECT CustomerID, PreferredOrderCat, OrderCount, OrderAmountHikeFromlastYear,
       CouponUsed, DaySinceLastOrder, CashbackAmount, PreferredPaymentMode
  FROM customer_churn
 WHERE MaritalStatus = 'Married'
   AND CityTier = 1
   AND OrderCount > (SELECT AVG(OrderCount) FROM customer_churn);

-- Q18 (a). Create the customer_returns table and insert the data
DROP TABLE IF EXISTS customer_returns;

CREATE TABLE customer_returns (
    ReturnID     INT PRIMARY KEY,
    CustomerID   INT NOT NULL,
    ReturnDate   DATE NOT NULL,
    RefundAmount INT NOT NULL,
    FOREIGN KEY (CustomerID) REFERENCES customer_churn(CustomerID)
);

INSERT INTO customer_returns (ReturnID, CustomerID, ReturnDate, RefundAmount) VALUES
    (1001, 50022, '2023-01-01', 2130),
    (1002, 50316, '2023-01-23', 2000),
    (1003, 51099, '2023-02-14', 2290),
    (1004, 52321, '2023-03-08', 2510),
    (1005, 52928, '2023-03-20', 3000),
    (1006, 53749, '2023-04-17', 1740),
    (1007, 54206, '2023-04-21', 3250),
    (1008, 54838, '2023-04-30', 1990);

-- Q18 (b). Returns and customer details for churned customers who complained
SELECT r.ReturnID, r.ReturnDate, r.RefundAmount, c.*
  FROM customer_returns AS r
  JOIN customer_churn AS c ON c.CustomerID = r.CustomerID
 WHERE c.ChurnStatus = 'Churned'
   AND c.ComplaintReceived = 'Yes';

SET SQL_SAFE_UPDATES = 1;
