1)
create table student(
  id int primary key,
  name varchar(30),
  gpa decimal(3,2));
![1000011335](https://github.com/user-attachments/assets/f09aee93-9b15-46bf-a3ef-7d33137ef19b)
2)
ALTER table student add department varchar(10);
![1000011335](https://github.com/user-attachments/assets/7e8e3bbb-d662-43b2-8a0e-fce863c83994)
3)
ALTER table student drop department;
![1000011417](https://github.com/user-attachments/assets/fa55af6b-a1a3-4f28-8ac5-c6d226210870)
4)
insert into student values(1,"Riya",5.5);
 insert into student values(2,"Menaga",6.9);
 insert into student values(3,"Sneka",9.5);
![1000011418](https://github.com/user-attachments/assets/fe46d55a-3fc3-4d4d-82ad-f308f010982d)
5)
insert into student values(4,"Mathi",7.0),(5,"Preethi",9.1),(6,"Meera",6.2);
![1000011419](https://github.com/user-attachments/assets/de4dd61c-6954-48d3-aef9-8f25a73a1aa7)
6)
insert into student(id,name) values(7,"Shree");
![1000011420](https://github.com/user-attachments/assets/e959d4e6-77de-4278-9075-6fd1f808404d)
7)
select *from student;
![1000011421](https://github.com/user-attachments/assets/9f9c4b87-7957-4546-8e2f-ab77672ee478)
8)
create table employee(
emp_id int,
ename varchar(20),
job varchar(30),
salary int);
insert into employee values(1,'Priya','Teacher',55000);
insert into employee values(2,'Deva','Engineer',80000);
insert into employee values(3,'Mathi','HR',90000);
insert into employee values(4,'Pooja','CEO',95000);
insert into employee values(5,'Preethi','Manager',58000);
insert into employee values(6,'Dharshini','Dentist',60000);
insert into employee values(7,'Sneha','HR',85000);
insert into employee values(8,'Rithani','Professor',92000);
insert into employee values(9,'Shree','Manager',57000);
insert into employee values(10,'Swetha','CEO',95000);
![1000011423](https://github.com/user-attachments/assets/95be8854-3510-4f1d-a1c6-242148a3d268)
9)
select * from employee
where ename="Dharshini";
![1000011424](https://github.com/user-attachments/assets/dfe44485-0feb-416f-9410-c9bf847adcd8)
10)
select * from employee
where ename<>"Dharshini";
![1000011425](https://github.com/user-attachments/assets/eba6d45b-ffaf-4c5c-9c7c-1b43a99f0fd6)
11)
select emp_id,ename from employee
where ename<>"Dharshini";
![1000011426](https://github.com/user-attachments/assets/7fb22c2e-cc51-44f9-a9c7-e5962b1a294b)
12)
select * from employee
where salary>90000;
![1000011427](https://github.com/user-attachments/assets/10d5d9fb-8a6f-45e8-b575-122fb5d07a89)
13)
select * from employee
where salary<80000 and job="Manager";
![1000011428](https://github.com/user-attachments/assets/d682c6ab-a63d-4342-a9e8-33a850708fb4)
14)
select * from employee
where job="Manager"or job="HR";
![1000011429](https://github.com/user-attachments/assets/cad56baa-c4a7-4bf5-8d0e-d1bdec9d7bc8)
15)
select * from employee
where job in ("HR","CEO");
![1000011430](https://github.com/user-attachments/assets/95946d2c-b8b5-4a9d-8889-27dc8833ea11)
16)
select * from employee
where job NOT IN ("CEO","Manager");
![1000011431](https://github.com/user-attachments/assets/ed2260a2-c28d-4a12-896d-589429955cde)
17)
select * from employee
where salary between 50000 and 80000;
![1000011432](https://github.com/user-attachments/assets/64cd0978-0879-48ff-bb5d-be4263a31074)
18)
select * from employee
limit 5;
![1000011433](https://github.com/user-attachments/assets/e5139bb8-12f3-4599-aa1a-5a4640fa4c18)
19)
select * from employee
where ename like 'D%';
![1000011434](https://github.com/user-attachments/assets/f4caf022-267b-42d7-8b8e-3805107d3cd7)
20)
select * from employee
where ename not like 'D%';
![1000011435](https://github.com/user-attachments/assets/39361af8-7278-4b16-83e3-3ac9c1704948)
21)
select * from employee
where ename  like 'S%A';
![1000011436](https://github.com/user-attachments/assets/3c57c4c5-8d1a-47a7-8c7a-e5aa64b8179f)
22)
select * from employee
where ename  like '%i%';
![1000011437](https://github.com/user-attachments/assets/6841b562-7d6c-42b9-b4fd-5f6d294d94f4)
23)
select * from employee
where ename  like '__i%';
![1000011438](https://github.com/user-attachments/assets/1da2d00d-e216-4264-83c9-530c18ec3cea)
24)
update employee set job="scientist";
![1000011439](https://github.com/user-attachments/assets/8d164b5b-b621-459e-baf9-6fa18a56a749)
25)
update employee set job="Scientist" where job="Dentist";
![1000011440](https://github.com/user-attachments/assets/472bd3ee-1d90-4e83-a380-018dda783450)
26)
delete from employee where emp_id=10;
![1000011441](https://github.com/user-attachments/assets/91f95162-f44d-4cef-8cb2-1e66f4ba04f1)
27)
select distinct job from employee;
![1000011442](https://github.com/user-attachments/assets/027dff74-aa71-4765-aee5-2b99ef16815b)
28)
select * from employee
order by ename;
![1000011443](https://github.com/user-attachments/assets/1126f76a-b149-4a0a-bdab-951b06772fc9)
29)
select * from employee
order by salary desc;
![1000011444](https://github.com/user-attachments/assets/a6eacb6a-90f2-4b50-b365-d8465706a5fc)
30)
select * from employee
order by salary ,job;
![1000011445](https://github.com/user-attachments/assets/a87d8f6f-fc0c-4c21-b760-acfbb8488fd0)
31)
select * from employee
where job="Scientist"
order by salary;
![1000011446](https://github.com/user-attachments/assets/b554cc3c-b528-46f1-a623-b94cd3faf3ff)
32)
select * from employee
order by job;
![1000011448](https://github.com/user-attachments/assets/5b33b0ab-d3d9-4f57-b863-594d176bd606)
33)
select * from employee
order by (case job
         when "CEO" THEN 1
         WHEN "HR" THEN 2
         WHEN "Scientist" THEN 3
         WHEN "Engineer" THEN 4
         WHEN "Professor" THEN 5
         WHEN "Manager" THEN 6
         ELSE 10
         END);
![1000011449](https://github.com/user-attachments/assets/758a62e8-8348-4335-84c3-b7dfd3741d44)
34)
select * from employee
order by (case job
         when "CEO" THEN 1
         WHEN "HR" THEN 2
         WHEN "Scientist" THEN 3
         WHEN "Engineer" THEN 4
         WHEN "Professor" THEN 5
         WHEN "Manager" THEN 6
         ELSE 10
         END),ename;
![1000011450](https://github.com/user-attachments/assets/df0aeddb-9cde-4057-9931-c0dc19649ee1)
35)
select count(*) from employee;
![1000011451](https://github.com/user-attachments/assets/4f43ef32-26ad-41f2-8f33-b1560217cbea)
36)
select count(*)total_employees from employee;
![1000011452](https://github.com/user-attachments/assets/764b9e56-53da-4ca0-9299-01c1ca9e1f67)
37)
select COUNT(*)TOTAL_HR from employee
where job="HR";
![1000011453](https://github.com/user-attachments/assets/fce57756-c0f0-48c2-9d3c-b18ca41b2229)
38)
select avg(salary) from employee 
where job="HR";
![1000011454](https://github.com/user-attachments/assets/2f6ec0c1-65a1-4c0d-bc57-f6441bba326e)
39)
select sum(salary) from employee 
where job="Manager";
![1000011456](https://github.com/user-attachments/assets/37c7a9f8-8f1f-4cbb-b2fc-e293f26cb8cc)
40)
select max(salary) from employee;
![1000011455](https://github.com/user-attachments/assets/13b7cbce-d582-4b67-a0bb-428dc2fcabf9)
41)
select min(salary) from employee;
![1000011457](https://github.com/user-attachments/assets/8b825463-9aed-4412-8dc2-0bcc0a2f3b82)
42)
select ename,format(salary,0) salary from employee;
![1000011458](https://github.com/user-attachments/assets/a38e5be2-c2b6-47eb-b886-4397fba3e6f6)
43)
select ucase(ename) name,salary from employee;
44)
select ename,char_length(ename) char_count from employee;
45)
select ename,concat("Rs",salary) from employee;
46)
select ename,left(job,3) from employee;
47)
alter table employee add column hire_date date
![1000011459](https://github.com/user-attachments/assets/c5cae96f-f2e0-4b6c-92a8-0829332ef3f1)
48)
update employee set hire_date="2005-08-18";
![1000011460](https://github.com/user-attachments/assets/eeb97af1-c09c-4523-ad51-d225c059cf43)
49)
update employee set hire_date="2005-08-18"
where job="Scientist";
![1000011461](https://github.com/user-attachments/assets/f2d019a0-ddc8-4240-850a-bab609a95c28)
50)
select now();
to display current time
51)
select date();
![1000011462](https://github.com/user-attachments/assets/bd731a11-41d5-4ec0-90d0-a3f5208f63b7)
52)
select date_format(date(),"%d/%m/%y");
to format the date as date/month/year
53)
select datediff(curdate(),"2017-01-11");
54)
select date_add(curdate(),interval 1 day)as"After one day";
select date_add(curdate(),interval 1 week)as"After one week";
55)
select job,avg(salary) from employee group by job;
![1000011463](https://github.com/user-attachments/assets/ef9c969d-80e6-4639-b548-ee5221d5cf0d)
56)
select job,salary from employee group by job;
![1000011464](https://github.com/user-attachments/assets/23ef3c3d-5e4e-4c83-b47a-20612302824a)
57)
select job,salary from employee group by job;
![1000011465](https://github.com/user-attachments/assets/c0238ff2-8c99-42ac-a6ed-5ed72c7329d2)
58)
select job,ename from employee group by job;
![1000011466](https://github.com/user-attachments/assets/c6f29284-8d52-4ead-abca-90f744be8819)
59)
select job,count(emp_id) from employee group by job
having count(emp_id)>1;
![1000011467](https://github.com/user-attachments/assets/1386df2b-6edc-49f8-b0dd-f6b0848a109f)
60)
select job,count(emp_id) from employee group by job
having count(emp_id)>1
order by job;
![1000011468](https://github.com/user-attachments/assets/100d8dc5-6c7b-4faf-b14d-68aff896a51d)
61)
select job,count(emp_id) from employee where salary>80000 group by job
having count(emp_id)>1
order by job;
![1000011469](https://github.com/user-attachments/assets/3a28066a-8458-471a-a6a5-79f6c541ad8b)
62)
create table employee(
emp_id int AUTO_INCREMENT,
ename varchar(20) not null,
job varchar(30) default 'unassigned',
salary int,
pan varchar(30) unique,
check (salary>50000)
);
![1000011470](https://github.com/user-attachments/assets/89b51ec8-f4c5-4a85-a96f-ace164d33bb6)
63)
alter table employee
modify ename varchar(30) not null;
64)
alter table employee
alter job set default 'unassigned';
65)
alter table employee
alter job drop default;
66)
alter table employee
add constraint check_salary check (salary>50000);
67)
CREATE table branch(
  branch_id int primary key,
  br_name varchar(30) not null,
  addr varchar(150));
insert into Branch values(1,'Salem','17,AST COMPLEX'),(2,'Namakkal','7,Nehru stree'),(3,'Theni','28,Rajaji colony');
![1000011473](https://github.com/user-attachments/assets/5195efd6-58d7-4f16-84e8-50d93a70c309)
68)
create table employee(
emp_id int ,
ename varchar(20),
job varchar(30),
salary int,
branch_id int,
constraint fr_branchid foreign key(branch_id) references branch(branch_id)
);
insert into employee values(1,'Priya','Teacher',55000,2);
insert into employee values(2,'Deva','Engineer',80000,3);
insert into employee values(3,'Mathi','HR',90000,1);
insert into employee values(4,'Pooja','CEO',95000,2);
insert into employee values(5,'Preethi','Manager',58000,3);
insert into employee values(6,'Dharshini','Dentist',60000,1);
insert into employee values(7,'Sneha','HR',85000,2);
insert into employee values(8,'Rithani','Professor',92000,3);
insert into employee values(9,'Shree','Manager',57000,2);
insert into employee values(10,'Swetha','
![1000011474](https://github.com/user-attachments/assets/6405a714-e16c-45f8-a660-acf684ebf976)
CEO',95000,3);
69)
create index name_index on employee(ename);
creating index
70)
alter table 
drop index name_index;
71)
delete from Branch where branch_id=2;
![1000011475](https://github.com/user-attachments/assets/d51194dd-3820-4346-9109-1f95d7ae9ec5)
72)
employee.emp_id,employee.ename,employee.job,branch.br_name from employee join Branch
on employee.branch_id=branch.branch_id;
![1000011476](https://github.com/user-attachments/assets/9367d95e-a5d1-4758-bed2-8396bb720cef)
73)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee inner join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;
![1000011477](https://github.com/user-attachments/assets/b3d4ba7c-7296-4a36-a881-228f0fc72f47)
74)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee left join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;
![1000011478](https://github.com/user-attachments/assets/715f8d24-a76d-4159-adda-e7119f9390e6)
75)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee cross join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;
![1000011478](https://github.com/user-attachments/assets/344e53bb-cfeb-472d-9667-817924244c9b)
76)
select b.br_name,count(e.emp_id)
from branch as b join employee as e
on b.branch_id =e.branch_id 
group by e.branch_id;
![1000011479](https://github.com/user-attachments/assets/ffe3cf3b-8f7d-48da-914f-e46b0150ab25)
77)
select * from employee
where branch_id=(select branch_id from branch where br_name='Salem');
![1000011480](https://github.com/user-attachments/assets/a9dbd9c9-1c77-46b7-8871-6b46a79f0c32)
78)
select * from employee
where salary=(select min(salary) from employee
79)
select branch_id,br_name from branch
where exists (select * from employee where job = "Manager" and branch.branch_id=employee.branch_id);
![1000011481](https://github.com/user-attachments/assets/25ff2ca8-da38-4589-88bf-28e8ed4930c5)
80)
select * from branch 
where branch_id= any(
select branch_id from employee  where salary >60000);
81)
select * from employee
where branch_id<>all(
select * from branch 
where br_name="salem");
82)
CREATE VIEW emp_br as 
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee join Branch
on employee.branch_id=branch.branch_id;
select * from emp_br;
![1000011482](https://github.com/user-attachments/assets/96a54826-14c7-4271-ac72-18078716a4bd)
83)
select * from emp_br
where job ="Manager";
![1000011483](https://github.com/user-attachments/assets/6b0f1306-00fa-405e-9c35-5b90004d5631)
84)
drop view emp_br;



























































































































































