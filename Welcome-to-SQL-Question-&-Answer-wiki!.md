Welcome to **SQL DB Question & Answer** InterviewPreparation wiki!

**Q1. Query to find nth highest salary**

Below is the Employees table.

ID | Name | Salary  
--- | ---- | ----- 
1 | Ben | 6000 
2 | Mark | 8000 
3 | John | 4000 
4 | Paul | 7000 

* To Find `Highest` Salary, use `Max()` function on salary column
```
SELECT MAX(Salary) from Employees;
```

* To Find `2nd Highest` Salary, use `Max()` function on salary column
```
SELECT MAX(Salary) from Employees WHERE Salary < (SELECT MAX(Salary) from Employees);
```
* To Find `3rd Highest` Salary, use `Max()` function on salary column
```
SELECT TOP 1 Salary from 
(SELECT DISTINCT TOP 3 Salary FROM Employees ORDER BY Salary DESC) RESULT
ORDER BY Salary;
```

**Q2. Query to find the Employee hired in last n Days/Months/Years**

ID | Name | Salary | HireDate  
--- | ---- | ----- | -------- 
1 | Ben | 6000 | 4/10/2016 
2 | Mark | 8000 | 3/14/2016 
3 | John | 4000 | 4/21/2016
4 | Paul | 7000 | 1/12/2016 

* To Find Employee hired in `last 3 Months`.
```
SELECT * FROM Employees 
WHERE DATEDIFF(MONTH, HireDate, GETDATE()) BETWEEN 1 AND 3
ORDER BY HireDate DESC;
```

* To Find Employee hired in `last 30 Days`.
```
SELECT * FROM Employees 
WHERE DATEDIFF(DAY, HireDate, GETDATE()) BETWEEN 1 AND 1
ORDER BY HireDate DESC;
```

* To Find Employee hired in `last 1 Year`.
```
SELECT * FROM Employees 
WHERE DATEDIFF(YEAR, HireDate, GETDATE()) BETWEEN 1 AND 12
ORDER BY HireDate DESC;
```
* **GETDATE()** - Function to get the todays date

**Q3. Query to find rows that contains only numeric data**

ID | Value 
--- | ----
1 | 123 
2 | ABC 
3 | XYZ 
4 | 678 
5 | SRT 

```
SELECT * FROM TestTable  WHERE ISNUMERIC(Value) = 1;
```
* **ISNUMERIC()** - Is a Function, `returns 1` when the input expression returns to valid numeric data type else `returns 0`.

**Q4. Query to find Department with highest number of Employees**

DepartmentID | DepartmentName
--- | ----
1 | IT 
2 | HR 
3 | Payroll 
4 | Admin 

ID | EmployeeName | DepartmentID  
--- | ---- | ----- 
1 | Ben | 1 
2 | Mark | 1 
3 | John | 2 
4 | Paul | 3
5 | Julie | NULL 

```
SELECT TOP 1 DepartmentName
FROM Employees
JOIN Departments
ON Employees.DepartmentID = Departments.DepartmentID
GROUP BY DepartmentName
ORDER BY COUNT(*) DESC
``` 

**Q5. Difference between Inner Join & Left Join & Right Join**
* **Inner Join OR Join** - Given Matching rows only. Non-Matched rows will be eliminated.
```
SELECT EmployeeName, DepartmentName
FROM Employees
INNER JOIN Departments
ON Departments.DepartmentID = Employees.DepartmentID

** Note: This query will give only 4 rows. Record for Julie will not come, bcz Julie does not have any department assigned to it. Hence its non-matching rows.
```
* **Left Join OR Left Outer Join** - Will give all rows from Left table including non-matching rows.
```
SELECT EmployeeName, DepartmentName
FROM Employees
LEFT JOIN Departments
ON Departments.DepartmentID = Employees.DepartmentID

** Note: This query will give all 5 rows from left table including Record of Julie.
```
* **Right Join OR Right Outer Join** - Will give all rows from Right table including non-matching rows.
```
SELECT EmployeeName, DepartmentName
FROM Employees
RIGHT JOIN Departments
ON Departments.DepartmentID = Employees.DepartmentID

** Note: Again Record for Julie will not come and all rows from Department will come. For Admin, Employee column will be NULL.
```
* **Full Join** - Will give all rows from Right & Left table including Matching & non-matching rows.
```
SELECT EmployeeName, DepartmentName
FROM Employees
Full JOIN Departments
ON Departments.DepartmentID = Employees.DepartmentID
```
* Inner Join & Join, both are same.

**Q6. How to join 3 tables**

GenderID | Gender
--- | ----
1 | Male 
2 | Female 

DepartmentID | DepartmentName
--- | ----
1 | IT 
2 | HR 
3 | Payroll 

ID | EmployeeName | DepartmentID | GenderID
--- | ---- | ----- | ----
1 | Ben | 1 | 1 
2 | Mark | 1 | 2
3 | John | 2 | 1 
4 | Paul | 2 | 2 
5 | Julie | 3 | 1 

```
SELECT EmployeeName, DepartmentName, Gender
FROM Employees
JOIN Departments ON Employees.DepartmentID = Departments.DepartmentID
JOIN Genders ON Employees.GenderID = Genders.GenderID
```
* To know, how many Male/Female employees are there in each Department.
```
SELECT DepartmentName, Gender, COUNT(*) AS TotalEmployees
FROM Employees
JOIN Departments ON Employees.DepartmentID = Departments.DepartmentID
JOIN Genders ON Employees.GenderID = Genders.GenderID
GROUP BY DepartmentName, Gender
ORDER BY DepartmentName, Gender
```

**Q7. List different types of Joins available**
* Inner Join, Left Join, Right Join, Full Join & Cross Join

**Q8. Tell me the purpose of Right Join**
* Right Join returns all rows from right table irrespective of whether a match exist in left table or not.
Example: Retrieve all the Department & EmployeeName irrespective of whether a Department has Employee or not.

```
SELECT Department, EmployeeName
FROM Employees
RIGHT JOIN Departments ON Employees.DepartmentID = Departments.DepartmentID
```
**Q9. With Same example any other purpose of Right Join**
* Can be used to display Department & Total Employee count 

```
SELECT Department, COUNT(Employees.DepartmentID) AS TotalEmployee
FROM Employees
RIGHT JOIN Departments ON Employees.DepartmentID = Departments.DepartmentID
GROUP BY DepartmentName
ORDER BY TotalEmployee

* Note : Should not use COUNT(*), it will return wrong result
```

**Q10. Can we join two tables without primary foreign key relation**
* Yes, We can join two tables without primary foreign key relation as long as column values involve in the join can be converted to one type.
* Even if data type is different of that joining column, as long as column value can be converted to one type.

**Q11. If primary foreign key relation is not mandatory for 2 tables to be joined then what is the use of these keys?**
* **Primary Keys** enforces the uniqueness of values over one or more columns. In the Department table if DepartmentID column is not Primary key column, 2 or more department may end up having same DepartmentID. In such case it will be impossible to distinguished based on DepartmentID column value
* **Foreign Key** enforces `Referential Integrity`. Without foreign key constraint on DepartmentID column in Employee table. It is possible to insert Employee record with the value DepartmentID column that does not exist in Departments table.Due to this, Employee table record  may have orphan row where Referential Integrity is lost.
