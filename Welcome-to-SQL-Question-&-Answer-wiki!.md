Welcome to **SQL DB Question & Answer** InterviewPreparation wiki!

**Q1. How to find nth highest salary?**

Below is the Employees table.

ID | Name | Salary  
--- | ---- | ----- 
1 | Ben | 6000 
2 | Mark | 8000 
3 | John | 4000 
4 | Paul | 7000 

To Find `Highest` Salary, use `Max()` function on salary column
```
SELECT MAX(Salary) from Employees;
```

To Find `2nd Highest` Salary, use `Max()` function on salary column
```
SELECT MAX(Salary) from Employees WHERE Salary < (SELECT MAX(Salary) from Employees);
```
To Find `3rd Highest` Salary, use `Max()` function on salary column
```
SELECT TOP 1 Salary from 
(SELECT DISTINCT TOP 3 Salary FROM Employees ORDER BY Salary DESC) RESULT
ORDER BY Salary;
```

**Q2.**

