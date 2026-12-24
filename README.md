[Employee_Database_Management.sql](https://github.com/user-attachments/files/36823161/Employee_Database_Management.sql)
CREATE DATABASE Employee_Management;
USE Employee_Management;
SELECT DATABASE();
CREATE TABLE Departments (
Department_ID INT PRIMARY KEY,
Department_Name VARCHAR(50) NOT NULL
);
SHOW TABLES;
DESC Departments;
CREATE TABLE Employees (
Employee_ID INT PRIMARY KEY,
First_Name VARCHAR(50) NOT NULL,
Last_Name VARCHAR(50) NOT NULL,
Email VARCHAR(100) UNIQUE,
Salary DECIMAL(10,2),
Hire_Date DATE,
Department_ID INT,
FOREIGN KEY (Department_ID)
REFERENCES Departments(Department_ID)
);
SHOW TABLES;
DESC Employees;
SHOW TABLES;
INSERT INTO Departments
(Department_ID, Department_Name)
VALUES
(101, 'Human Resources'),
(102, 'IT'),
(103, 'Marketing'),
(104, 'Finance'),
(105, 'Operations'),
(106, 'Sales');
SELECT * FROM Employees;
INSERT INTO Employees
(Employee_ID, First_Name, Last_Name, Email,
 Salary, Hire_Date, Department_ID)
VALUES
(1, 'Rahul', 'Sharma', 'rahul@company.com', 45000.00, '2023-01-15', 102),

(2, 'Priya', 'Verma', 'priya@company.com', 38000.00, '2022-06-10', 101),

(3, 'Aman', 'Gupta', 'aman@company.com', 52000.00, '2021-09-20', 103),

(4, 'Sneha', 'Singh', 'sneha@company.com', 42000.00, '2023-03-12', 104),

(5, 'Arjun', 'Mehta', 'arjun@company.com', 60000.00, '2020-11-05', 102),

(6, 'Neha', 'Agarwal', 'neha@company.com', 35000.00, '2024-02-18', 105),

(7, 'Karan', 'Malhotra', 'karan@company.com', 48000.00, '2022-08-25', 106),

(8, 'Riya', 'Kapoor', 'riya@company.com', 55000.00, '2021-04-14', 103),

(9, 'Vikas', 'Yadav', 'vikas@company.com', 32000.00, '2024-05-01', 101),

(10, 'Ananya', 'Mishra', 'ananya@company.com', 47000.00, '2022-12-19', 105),

(11, 'Aditya', 'Jain', 'aditya@company.com', 65000.00, '2019-07-22', 102),

(12, 'Pooja', 'Saxena', 'pooja@company.com', 40000.00, '2023-06-08', 104),

(13, 'Rohit', 'Tiwari', 'rohit@company.com', 37000.00, '2024-01-11', 106),

(14, 'Meera', 'Joshi', 'meera@company.com', 58000.00, '2020-03-30', 103),

(15, 'Sahil', 'Bansal', 'sahil@company.com', 43000.00, '2023-10-16', 105);
SELECT * FROM Employees;
SELECT COUNT(*) AS Total_Employees
FROM Employees;
SELECT MAX(Salary) AS Highest_Salary
FROM Employees;
SELECT MIN(Salary) AS Lowest_Salary
FROM Employees;
SELECT AVG(Salary) AS Average_Salary
FROM Employees;
SELECT SUM(Salary) AS Total_Salary_Expense
FROM Employees;
SELECT Department_ID, COUNT(*) AS Employee_Count
FROM Employees
GROUP BY Department_ID;
SELECT Department_ID, AVG(Salary) AS Average_Salary
FROM Employees
GROUP BY Department_ID;
SELECT Department_ID, SUM(Salary) AS Total_Department_Salary
FROM Employees
GROUP BY Department_ID;
SELECT
    Employees.Employee_ID,
    Employees.First_Name,
    Employees.Last_Name,
    Departments.Department_Name,
    Employees.Salary
FROM Employees
INNER JOIN Departments
ON Employees.Department_ID = Departments.Department_ID;
SELECT
    Departments.Department_Name,
    COUNT(Employees.Employee_ID) AS Total_Employees,
    ROUND(AVG(Employees.Salary), 2) AS Average_Salary,
    SUM(Employees.Salary) AS Total_Salary
FROM Departments
LEFT JOIN Employees
ON Departments.Department_ID = Employees.Department_ID
GROUP BY Departments.Department_ID, Departments.Department_Name
ORDER BY Total_Salary DESC;
SELECT *
FROM Employees
ORDER BY Salary DESC;
SELECT First_Name, Last_Name, Salary
FROM Employees
ORDER BY Salary DESC
LIMIT 5;
SELECT *
FROM Employees
WHERE Salary BETWEEN 35000 AND 50000;
SELECT *
FROM Employees
WHERE Department_ID IN (101, 102, 103);
SELECT *
FROM Employees
WHERE First_Name LIKE 'A%';
SELECT
    First_Name,
    Last_Name,
    Salary,
    CASE
        WHEN Salary >= 55000 THEN 'High Salary'
        WHEN Salary >= 40000 THEN 'Medium Salary'
        ELSE 'Low Salary'
    END AS Salary_Category
FROM Employees;
SELECT First_Name, Last_Name, Salary
FROM Employees
WHERE Salary > (
    SELECT AVG(Salary)
    FROM Employees
);
SELECT
    Department_ID,
    AVG(Salary) AS Average_Salary
FROM Employees
GROUP BY Department_ID
HAVING AVG(Salary) > 45000;
SELECT
    D.Department_Name,
    COUNT(E.Employee_ID) AS Total_Employees,
    ROUND(AVG(E.Salary), 2) AS Average_Salary,
    MAX(E.Salary) AS Highest_Salary,
    MIN(E.Salary) AS Lowest_Salary
FROM Departments D
LEFT JOIN Employees E
ON D.Department_ID = E.Department_ID
GROUP BY D.Department_ID, D.Department_Name
ORDER BY Average_Salary DESC;
UPDATE Employees
SET Salary = 50000
WHERE Employee_ID = 1;
UPDATE Employees
SET Department_ID =105
WHERE Employee_ID = 2;
DELETE FROM Employees
WHERE Employee_ID = 15;
ALTER TABLE Employees
ADD Phone VARCHAR(15);
ALTER TABLE Employees
RENAME COLUMN Phone TO Phone_Number;
SELECT *
FROM Employees
WHERE Phone_Number IS NULL;
SELECT
    First_Name,
    COALESCE(Phone_Number, 'Not Available') AS Phone
FROM Employees;
ALTER TABLE Employees
ADD CONSTRAINT chk_salary
CHECK (Salary > 0);
ALTER TABLE Employees
ADD Employment_Status VARCHAR(20) DEFAULT 'Active';
CREATE VIEW Employee_Details AS
SELECT
    E.Employee_ID,
    E.First_Name,
    E.Last_Name,
    D.Department_Name,
    E.Salary
FROM Employees E
INNER JOIN Departments D
ON E.Department_ID = D.Department_ID;
ALTER TABLE Employees
ADD Manager_ID INT;
UPDATE Employees
SET Manager_ID = 11
WHERE Employee_ID IN (1, 6, 10);

UPDATE Employees
SET Manager_ID = 5
WHERE Employee_ID IN (2, 4, 8);

UPDATE Employees
SET Manager_ID = 14
WHERE Employee_ID IN (3, 7, 9, 12, 13);
SELECT
    E.First_Name AS Employee_Name,
    M.First_Name AS Manager_Name
FROM Employees E
LEFT JOIN Employees M
ON E.Manager_ID = M.Employee_ID;
SELECT
    D.Department_Name,
    E.First_Name,
    E.Last_Name,
    E.Salary
FROM Employees E
JOIN Departments D
ON E.Department_ID = D.Department_ID
WHERE E.Salary = (
    SELECT MAX(E2.Salary)
    FROM Employees E2
    WHERE E2.Department_ID = E.Department_ID
);
SELECT
    E.First_Name,
    E.Last_Name,
    D.Department_Name,
    E.Salary
FROM Employees E
JOIN Departments D
ON E.Department_ID = D.Department_ID
WHERE E.Salary > (
    SELECT AVG(E2.Salary)
    FROM Employees E2
    WHERE E2.Department_ID = E.Department_ID
);
SELECT D.Department_Name
FROM Departments D
LEFT JOIN Employees E
ON D.Department_ID = E.Department_ID
WHERE E.Employee_ID IS NULL;
SELECT SUM(Salary) AS Monthly_Salary_Expenditure
FROM Employees;
SHOW TABLES;
SELECT COUNT(*) AS Total_Employees
FROM Employees;
SELECT * FROM Employee_Details;
SELECT COUNT(*) AS Total_Departments
FROM Departments;
<img width="1920" height="1080" alt="Screenshot (170)" src="https://github.com/user-attachments/assets/d0e2e709-2cf3-4d5e-9231-d62c7f1bc423" />
<img width="1920" height="1080" alt="Screenshot (171)" src="https://github.com/user-attachments/assets/f86060ee-7fc5-46a3-a400-71ce171e4a01" />
<img width="1920" height="1080" alt="Screenshot (172)" src="https://github.com/user-attachments/assets/1725dd7a-c7e1-48c6-9b79-386f1f3bdcce" />
