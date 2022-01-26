## using with in SQL

### total number of employees in a dept whose salary is more than avg of the dept

> `WITH RECURSIVE REC_cte AS
(
select e.emp_no,e.first_name,e.last_name,d.dept_no,max(s.salary) as salary from  
(select * from employees limit 500) e
inner join salaries s
on e.emp_no = s.emp_no
inner join dept_emp d
on d.emp_no = e.emp_no
group by e.emp_no,e.first_name,e.last_name,d.dept_no
)
#Select C.emp_no,C.salary,Avg_sal,B.dept_no  from 
Select count(C.emp_no),B.dept_no  from 
(SELECT dept_no as dept_no,avg(salary) as Avg_sal FROM REC_cte 
group by dept_no) A
inner join REC_cte B
on B.dept_no= A.dept_no
inner join REC_cte C
on B.emp_no = C.emp_no
and C.salary > A.Avg_sal 
group by B.dept_no  ;`