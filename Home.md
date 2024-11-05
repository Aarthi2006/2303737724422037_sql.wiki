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






















































































