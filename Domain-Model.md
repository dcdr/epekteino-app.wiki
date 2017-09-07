Students use Epekteino to register for classes prior to each term. Epekteino computes a best fit across students, instructors and classrooms.
# Student
An individual who registers to attend classes. Is a Person.  
Has
* graduation date - date, determines class rank (senior, junior, etc.).
* classes - [class], the set of classes the student wishes to attend.
# Instructor
An individual who teaches a class. Is a Person.  
Has
* classes - [class], zero or more classes taught this term.
# Class
An instance of a course, taught by a specific instructor, in a specific room, at a specific time in this term. Is a Course.  
Has
* instructor - Instructor
* period - string, time of day that the class is offered.
* room - string, location that the class is offered.
* maxStudents - integer, maximum number of students, defaults to classroom capacity.
* minStudents - integer, minimum number of students.
* allowSplit - boolean, automatically create another class if interest exceeds maxStudents.

# Course
Subject matter taught by an instructor and learned by a student.  
Has
* name - string.
* description - string, what a student should expect to learn.
* syllabus - string, what a student should expect to do.
* prerequisites - [course], zero or more.

# Registrar
An individual who manages application data (classes, accounts, classrooms). Is a Person.

# Person
A general user of the application.  
Has
* given name - string.
* family name - string.
* email address - string (email format).
* password - string (optional).
* roles - [role], at least one.