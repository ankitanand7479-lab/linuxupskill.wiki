## 1.Count the total number of employees.
```
select count(*) from employees;
```
<img width="655" height="173" alt="image" src="https://github.com/user-attachments/assets/92511e2b-2ce4-447b-a4f4-f3d278f9fd6b" />

## 2. Get the average salary of all employees.
```
select avg(salary) from employees;
```
<img width="640" height="173" alt="image" src="https://github.com/user-attachments/assets/429e09c5-e86b-4723-af55-0dc2f53795d0" />

## 3. Find the maximum salary in the company.
```
salect max(salary) from employees;
```
<img width="681" height="166" alt="image" src="https://github.com/user-attachments/assets/b156c45b-c8dd-4e1c-a2c8-e80484245240" />

## 4. Get the minimum salary in department 80.
```
select min(salary) from employees
where department_id = 80;
```
<img width="725" height="215" alt="image" src="https://github.com/user-attachments/assets/391eba22-e2fc-432c-bb37-41e3c76acc46" />

## 5. Get total salary paid by each departments.
```
select department_id, sum(salary) from employees
group by department_id;
```
<img width="951" height="690" alt="image" src="https://github.com/user-attachments/assets/495e19a2-603a-4179-b27f-dbd7673ddfd6" />

## 6. Find number of employees per job title.
```
select job_id, count(*) from employees
group by job_id;
```
## 7. Get average salary per department.
```
select department_id, avg(salary) from employees
group by department_id;
``` 
## 8. Show departments with more than 5 employees.
```
select department_id, count(*) from employees
group by department_id
having count(*) > 5;
```
## 9. Count how many managers exist.
```
select count(*) from employees
where job_id like '%MAN' or job_id like '%MGR';
```
## 10. Get average commission percentage (excluding NULLs).
```
select avg(commission_pct) from employees
where commission_pct is not null;
```

