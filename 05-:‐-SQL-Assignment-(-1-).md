1 Display all columns name from the EMPLOYEES table.
```
desc employees
```
2 Retrieve the first and last names of all employees.
```
select first_name, last_name from employees
```
3 Show all employees whose salary greater then 4000 or less then 14000.
```
select employee_id, first_name, last_name, employees
salary whoose salary is > 4000 or salary < 14000
```
4 List employees whose salary is greater than 5000.
```
select employee_id, first_name, last_name,employees
salary whoose salary is > 5000
```
5 Find employees who work in department 90.
```
select employee_id, first_name, last_name, department_id from employees
whose department_id = 90
```
6 Display employees whose job_id is MAN.
```
select employee_id, first_name, last_name, job_id from employees
where job_id like '%MAN%'
```
7 List employees without department.
```
select employee_id, first_name, last_name, department_id from employees
whose department_id is null
```
8 Show employees with a commission percentage.
```
select employee_id, first_name, last_name, commission_pct from employees
whose commission_pct is not null
```
9 Get employees without a manager.
```
select employee_id, first_name, last_name, manager_id from employees
whose manager_id is null
```
10 Retrieve employee names and salaries, PF 10% of salary, HRA 12% of Salary and Total Salary = Salary+HRA-PF.
```
select first_name || ' ' || last_name "Full Name", salary, salary*.10 PF, salary*.12 HRA, salary+(salary*.12)-(salary*.10) "Total Salary" from employees
```
11 Select the employees whose last name start with ‘L’.
```
select first_name, last_name from employees
whose last_name starts with 'L%'
```
12 Select job IDs from employees table.
```
select job_id from employees
```
13 Find the employees in department 50.
```
select employee_id, first_name, last_name, department_id from employees
whose department_id = 50
```
14 List employees with first names starting with 'A'.
```
select employee_id, first_name, last_name from employees
whose first_name start with 'A%'
```
15 Find employees whose names contain the letter 'e'.
```
select employee_id, first_name, last_name from employees
whose name like '%e%' 
```
16 Display employees having First Name start with ‘P’ and working in department 80.
```
select employee_id, first_name, last_name, department_id from employees
where first_name start with 'P%' and department_id = 80
```
17 Show the full name (first + last name) of each employee.
```
select first_name || ' ' || last_name "Full Name" from employees
```
18 List employees where the salary is between 3000 and 6000.
```
select employee_id, first_name, last_name, salary from employees
where salary between 3000 and 6000
```
19 Show the employee’s first name who receive a commission.
``` 
select first_name, commission_pct from employees
whose commission_pct is not null
```
20 List employees who don’t receive a commission.
```
select employee_id, first_name, last_name, commission_pct from employees
whose commission_pct is null
```