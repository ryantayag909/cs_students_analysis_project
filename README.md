/* 
# cs_students_analysis_project
Student information, GPA, strenghts and weaknesses

This project analyzes a dataset of computer science students and their programming skills.

Tools used:
- MySQL
- SQL queries
- Data filtering and aggregation

Topics covered:
- GROUP BY and HAVING
- CASE statements
- Sorting with ORDER BY
- Aggregations

*/ 
-- Beginner Questions (Filtering & Sorting)
-- 1.	List all students who are interested in "Data Science".

select student_id, name, interested_domain from cs_students
where interested_domain = 'Data Science'
	

-- 2.	Show all students with GPA above 3.5.

select student_id, name, GPA from cs_students
where GPA > 3.5


-- 3.	Find all students whose major is "Computer Science" and are strong in Python.

select student_id, name, GPA, Python from cs_students
where major = 'Computer Science' and Python = 'Strong'


-- 4.	List the 5 youngest students whose future career is a data scientist

select student_id, name, age from cs_students
where future_career = 'Data Scientist'
order by age 
limit 5


-- 5.	Sort all students by GPA in descending order.

select student_id, name, GPA from cs_students
order by GPA DESC

-- Intermediate SQL Practice Questions
-- 1.	 Count students per Future Career Return Future_Career and total number of students, ordered highest to lowest.

select future_career, count(*) as total_number_of_students 
from cs_students
group by future_career 
order by total_number_of_students desc

-- 2.	 Average GPA per Interested Domain. Show only domains where the average GPA is above 3.5.

select interested_domain, avg(GPA) as GPA_AVG
from cs_students
group by interested_domain 
having GPA_AVG > 3.5

-- 3. Students strong in at least 2 programming languages. Return Name and how many strong skills they have.
select name,
    (case when python = 'strong' then 1 else 0 end +
     case when `sql` = 'strong' then 1 else 0 end +
     case when java = 'strong' then 1 else 0 end
    ) as strong_skill_count
from cs_students
where
    (
     case when  python = 'strong' then 1 else 0 end +
     case when `sql` = 'strong' then 1 else 0 end +
     case when  java = 'strong' then 1 else 0 end
    ) >= 2;
  
-- 4.	Find the highest GPA in each Interested Domain. Return Interested_Domain and the highest GPA in that domain. Order by highest to lowest.

select interested_domain, max(GPA) as highest_GPA
from cs_students 
group by interested_domain
order by highest_GPA desc

-- 5. Count how many students are weak in SQL

select count(*) as No_of_weak_students
from cs_students
where `SQL` like '%weak%'

-- 6.	Students whose GPA is above the overall average (Using a subquery).

select name, gpa 
from cs_students where gpa > (
select avg(GPA) from cs_students 
)

-- 7.	Count students by Gender and show only genders with more than 5 students
      select gender, count(gender) as count
      from cs_students
      group by gender
      having count(*) > 5

-- 8.	Find domains that have more than 1 student

select interested_domain, count(*) as count_of_students
from cs_students
group by interested_domain
having count(*) > 1
order by count_of_students desc

-- 9.	Show students sorted by skill strength priority 
-- Order by:
-- 1.	Python (Strong first)
-- 2.	SQL (Strong first)
-- 3.	GPA descending

SELECT Name, Python,`SQL`, GPA
FROM cs_Students
ORDER BY
    CASE WHEN Python = 'Strong' THEN 1 ELSE 2 END,
    CASE WHEN `SQL` = 'Strong' THEN 1 ELSE 2 END,
    GPA DESC;

-- 10.	Find students interested in AI or Machine Learning AND strong in Python

select student_id, name, interested_domain, python
from cs_students
where interested_domain in ('Artificial Intelligence', 'Machine Learning') and python = 'strong'

-- END  

