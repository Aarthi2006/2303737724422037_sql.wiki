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
































