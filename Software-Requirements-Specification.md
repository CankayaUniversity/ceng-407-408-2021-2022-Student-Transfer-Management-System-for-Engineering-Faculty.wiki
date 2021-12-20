# Software Requirements Specification 
## Table of Contents
* [Abstract](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#abstract)
* [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#1-introduction )
  - [Purpose of Document](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#11-purpose-of-document)
  - [Scope of Document](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#12-scope-of-document)
  - [Definitions, Abbreviations, Acronyms](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#13-definitions-abbreviations-acronyms)
  - [References](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#14-references)
* [Overall Description](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#2-overall-description)
  - [Product Description](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#21-product-description)
    - [System Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#211-system-interfaces)
    - [User Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#212-user-interfaces)
    - [Hardware Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#213-hardware-interfaces)
    - [Software Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#214-software-interfaces)
    - [Communication Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#215-communication-interfaces)
    - [Operations](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#216-operations)
  - [User Characteristics](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#22-user-characteristic)
  -  [Constraints](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#23-constraints)
  - [Assumptions and Dependencies](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#24-assumptions-and-dependencies)
* [Specific Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#3-specific-requirements)
  - [External Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#31-external-interfaces) 
  - [Functional Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
  - [Performance Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#33-performance-requirements)
  - [Database Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#34-database-requirements)
  - [Design Constraints](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#35-design-constraints)
  - [Software System Attributes](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#36-software-system-attributes)
    - [Reliability](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#361-reliability)
    - [Availability](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#362-availability)
    - [Security](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#363-security)
    - [Maintainability](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#364-maintainability)
    - [Portability](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#365-portability)

## Abstract

In Çankaya University, course transfers(or credit transfers) are made for three reasons in accordance with the regulations and directives; Undergraduate transfer, vertical transfer (via national DGS exam), and courses taken and completed at other universities (i.e., during summer school). During this period lots of request forms are signed and send to departments and all forms must be inspected by related instructor. Since all these operations are carried out by single person with in a limited time period, it is error prone . To minimize the mistakes due to nature of the process and reduce the overall processing time, there is a need for a web based course transfer automation system for the faculty which will help transfer coordinators manage course transfer process.

## 1. Introduction
### 1.1. Purpose of Document
This document is a software requirement feature for the web based Student Transfer Management System for Engineering Faculty (STMS) project. The document will not only define the product functions, user characteristics, constraints, and specific requirements of the system but also serve as a basis for the Software Design Document that will be prepared according to IEEE Std 1016-1998 [1].  The main objective of the project is a course transfer automation system that is needed for the faculty to help the transfer coordinators manage the course transfer process in order to minimize the errors arising from the nature of the process and reduce the total processing time. 

### 1.2. Scope of Document

The purpose of this project is manage the student transfer system by using a web-based course transfer automation system for the faculty which will help transfer coordinators manage the course transfer process. According to this purpose, this system will be used by students who want to transfer, department coordinators to decide which courses will be checked by instructors and prepare forms for sending to instructors which contain courses that have a similar curriculum with Çankaya University courses and these forms are sent by coordinators to instructors. After these steps, instructors decide on the course equivalency. To perform the decision the system will send a link to the chosen instructors via email. The instructors can reach the system by clicking on the link. End of all processes, the department head checks the forms prepared by the coordinator and accepts or rejects the transfer of students. In conclusion, the scope of our project is students, coordinators, instructors and heads of departments.

### 1.3. Definitions, Abbreviations, Acronyms

| Term          | Definition |
| ------------- | ------------- |
| STMS          | Student Transfer Management System for Engineering Faculty  |
| IEEE          | the Institute of Electrical and Electronics Engineers  |
| SRS           | Software Requirements Specification |
| DGS           | Dikey Geçiş Sınavı |
| i.e.          |  id est, which is Latin for “that is.”  |
| .NET          |  a framework that provides a programming guidelines that can be used to develop a wide range of applications |
| SQL           | Structured Query Language |
| TCP           | Transmission Control Protocol |
| IP            | Internet Protocol |

### 1.4. References

## 2. Overall Description
This section of the SRS describes the general factors that affect the Student Transfer Management System for Engineering Faculty and its requirements. This part provides a background for those requirements, which are defined in detail in Section 3 of the SRS, and makes them easier to understand. 

### 2.1. Product Description
The STMS allows transfer coordinators to manage the course transfer process which leads to minimizing the mistakes and reducing the overall processing time. In Çankaya University, course transfers(or credit transfers) are made for three reasons in accordance with the regulations and directives; Undergraduate transfer, vertical transfer (via national DGS exam), and courses taken and completed at other universities (i.e., during summer school).With the Student Transfer Management System for Engineering Faculty during this period all the requested forms will no longer be submitted, processed and sent to departments physically. 

#### 2.1.1. System Interfaces
The system will access the email and personal information of the lecturers in the university from student affairs in order to integrate them into the database of the system.At the same time, the system will access the course curriculum information of the departments from student affairs in order to integrate it into the database.

#### 2.1.2. User Interfaces
The system has 5  interfaces, such as admin, student, coordinator, lecturers and head of department.
The admin user is in charge of the system and gives the needed lecturers authorization within the system. The admin is not responsible with the student transfers. 

The student creates an account and completes their profile by uploading a scanned version of their transcript, filling the course equivalence opinion request (coer) form, adding personal information such as phone number, e-mail etc. and information about their nationality to the STMS. 

The coordinator is also required to create an account. After all the students have completed their course equivalence opinion request (coer) form and their transcript information the coordinator is able to examine the requests by screening all the individual students information. On one side of the screen the coordinator is able to view the students transcript and request form and on the other side of the screen he/she can create the list of courses according to the transcript, course name, course code and course credit. The finished course list will be sended to the head of department to review and submit the lists to the respective departments. The coordinators are able to review all the action statuses within the system and send reminders if needed.
 
The lecturers are not required to create an account since they won’t use the system as much as the coordinator. For easy access to the STMS after the department heads send the lists of courses to the departments, lecturers will receive an email with a time-limited link that provides access to the system. The lecturers are required to review the courses for course equivalency and approve or deny the request with the help of buttons. 

After all lecturers review the course equivalencies, the coordinator reviews the final course list and the head of department reviews and approves the final request forms.The head of department can review all the actions within the system and inspect the taken actions. As an output the system creates a list of the approved courses. 

#### 2.1.3. Hardware Interfaces
For users, there are no hardware interfaces required to run the software other than a computer capable of serving and displaying web pages.

#### 2.1.4. Software Interfaces
The system will be hosted on .NET Angular JS WINDOWS Hosting. The system depends on SQL for persistent data storage. For serving web pages and communicating with databases, .NETFramework version 3.5 is used.

#### 2.1.5. Communication Interfaces
An internet connection is required to run the system. The default communication protocol, encrypted communication control protocol, TCP / IP Internet protocol, the basic protocol provided by Windows Server and used between the web server with port 21 and the client will be used.

#### 2.1.6. Operations
The admin user shall be able to authorize required lecturers with user roles as required. 
The student users shall be able to fill the course equivalence opinion request (coer) form, upload their transcript, enter personal data.
The coordinator users shall be able to assign an assistant for themselves in the system, create a list of courses for each student and view personal information of students.
The lecturer users shall be able to review the course requests and approve or deny them.
The head of department shall be able to review all students' information and review the actions of the coordinator and lecturers. 

### 2.2. User Characteristic

### Student:
Students shall be able to register to the system.
Students shall be able to upload their transcripts to the system.

### Coordinator:
The coordinator shall be able to register to the system.
The coordinator shall be able to see the students' appeal and transcript.
The coordinator shall be able to send these documents to the related departments head according to the departments of courses in the transcript.
The coordinator shall be able to take the assessments' results from instructors thanks to this the coordinator shall be able to keep up with the process.
The coordinator shall be able to create a table that contains accepted courses for the transfer and send it to the departments head.

### Department head:
The department head shall be able to take the documents from the coordinator and approve them.
The department head shall be able to decide which instructors will check the courses.
The department head shall be able to see the accepted courses list and accept or reject the list.

### Instructors:
The instructors shall be able to reach the system if they get a link with an email.
The instructors shall be able to accept or reject the related courses.

### Admin:
The admin shall be able to modify the system.
The admin shall be able to identify to roles of users.


### 2.3. Constraints

The software development team obeys the IEEE standards [1, 2, 3, 4, 5, 6] for the software development process stated in the references section.
The system is accessible for only department coordinators, instructors and department heads. Department coordinators and department heads must have a registered e-mail and password. The instructors can only access the system with a link sent by the coordinator. The system only works on a web browser.

### 2.4. Assumptions and Dependencies

It is assumed that each user logs into the system via a device and a browser that can actively connect to the internet and run various script codes. 

## 3. Specific Requirements
### 3.1. External Interfaces
The system shall be able to get the departments course curriculum information and the email and personal information of the lecturers in the university from student affairs in order to integrate them into the database of the system.

### 3.2. Functional Requirements

Use Case Name: Register
 
Actors: Student, User(Dean, Coordinator, Head of department)

Goal: Creating an account for users

Pre-Condition: 
* Validity of Student Certificate 

Post-Condition:
* System saves student’s and user’s information. 
* Student and user have an account on the system. 

Exceptions: 
* Student and user can enter an invalid email address or department information. 
* Account can be already exists.
 
Main Flow: 

* Student and user enter their name, surname, e-mail address information.
* If the registered person is a student, he/she uploads his/her school information, which department he/she studied.
* Student and user create a password.

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/RegisterDiagram.jpg)


Use Case Name: Login
 
Actors: User (Student, Dean, Coordinator, Head of department)

Goal: Users login to the system with their account information

Pre-Condition: 

* Whether the user is registered in the system

Post-Condition:

* The user logs into the system.
* The user gains access to the system.

Exceptions: 

* The user information entered may be incomplete or incorrect.

Main Flow: 

* User enters e-mail and password information

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/LoginDiagram.png)

Use Case Name: Sort out accepted courses

Actors: Coordinator

Goal: Sort out the accepted courses and sending the accepted courses to the relevant department heads 

Pre-Condition:

* Coordinator accesses students' transcripts 
* Coordinator reaches the curricula of the departments in the school

Post-Condition:

* Department heads access accepted courses information

Main Flow:
 
* The coordinator accesses the transcripts of the students thanks to the system
* The coordinator reaches the curricula of the relevant departments.
* The transcripts and the courses in the curriculum are compared and sorted by the coordinator.
* Accepted courses are delivered to the relevant department heads.


![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/SortoutDiagram.png)

Use Case Name: Listing approved courses

Actors: Coordinator,

Goal: Coordinators list the courses approved by the instructors

Pre-Condition: 

* Lessons should be assessed by instructors
		
Post-Condition:

* Acceptance or rejection of the request

Exceptions: 

* Instructors forget to control the courses

Main Flow: 

* The coordinator takes the assessed courses

* The coordinator tabulates the courses which approved by instructors

* The coordinator send the table to the  dean.


![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/ListingApprovedCourses.png)

Use Case Name: Countdown

Actors: System

Goal:To check if the emails sent to the instructors are answered within a certain period of time.

Pre-Condition: 

* Department heads should choose instructors 

* System should send e-mail to instructors	
	
Post-Condition: 

* If there is no response within the specified day, the system will send a reminder e-mail. 

Exceptions: 

* If the instructors do not receive an email

* If email is sent to the wrong instructor 

Main Flow: 

* The system sends an e-mail to the selected instructors about the courses it will check.

* The countdown will start after the mail is sent.

* If there is no response during the countdown, the system sends a reminder e-mail.

* Countdown starts again



![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/Countdown.png)

Use Case Name: Mail

Actors: Instructors, Department Heads

Goal: Department heads choose the instructors which is going to check the lessons then system send them a link via e-mail

Pre-Condition: 

* Choosing the instructors to control the courses by the head of the department

* Department heads must reach the instructors database	
	
Post-Condition: 

* Lessons controlled by the instructors

Exceptions: 

* Department heads can choose the wrong instructors for courses

Main Flow: 

* The department heads take the tables of courses which should be approved by instructors

* Head of the department selects suitable instructors to check the courses on the list

* The system sends an e-mail to the selected instructors about the courses it will check.


![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/Mail.png)

Use Case Name: Student Document Upload

Actors: Student

Goal: Uploading scanned version of their Transcript and filling the course equivalence opinion request (coer) form.

Pre- Condition: 
* Students shall be logged in to the system

Post- Condition: 
* Coordinator, head of department and lecturers shall be able to view the documents

Exceptions: 
* The scanned transcript shall at least have the resolution of 300dpi 

Main Flow:
* Student shall upload their pre scanned transcript to the upload field
* Student shall fill the course equivalence opinion request (coer) form


![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/Student%20document%20upload.png)

Use Case Name: Defining User Roles

Actors: Admin

Goal: The admin shall be able to authorize lecturers within the university for user roles in the system.

Pre-Condition: 
* The admin shall be pre-determined 

Post- Condition: 
* Coordinator, head of department and lecturers’ roles shall all be determined.

Exceptions: 
* Empty roles shall not be allowed 

Main Flow:
* The admin shall fist authorize the head of department roles
* The coordinator roles shall be determined
* The lecturer roles shall be authorized

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/Defining%20User%20Roles.png)

Use Case Name: Reviewing Course Requests

Actors: Lecturers

Goal: The lecturer shall be able to accept or reject each course equivalence request for each student.

Pre- Condition: 
* The lecturer shall receive a email with a link to provide access to the system.

Post- Condition: 
* The head of department shall accept the revisions of the lecturers.

Exceptions: 
* The revisions shall be open for change.

Main Flow:
* The lecturer shall review the course equivalence request of the according student
* The lecturer shall be able to view the documents of the students .
* The lecturer shall decide whether to accept or reject the request.


![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/Reviewing%20Course%20Requests.png)

User Case Name: Courses Database
Actors: Admin,Coordinators,Instructors
Goal: Keeping the necessary information about the courses in the system so that the coordinators and instructors can access the resources to check the equivalence status of the courses.
Pre-Condition: 
*Admin must reach the school database for taking courses syllabus. 	
Post-Condition: 
Coordinator and instructors must reach the courses database.
Exceptions: 
*The content of the courses may change.
Main Flow: 
	                1. Admin take the courses syllabus from school database.
                        2. Make a courses database which reachable from instructors and coordinators.
                        3. If courses content change admin can update the courses


![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/Reviewing%20Course%20CoursesDatabase.png)

UUser Case Name: Instructor Database
Actors: Admin,Department Heads
Goal: Keeping the necessary information about the instructors in the system so that the departments head can choose appropriate instructors to check courses
Pre-Condition: 
*Admin must reach the school database for taking instructors’ information. 	
Post-Condition: 
Department Heads must reach the courses database.
Exceptions: 
* Instructors may leave school or new instructors 
may come to school
Main Flow: 
	                1. Admin take the instructors’ information from school database.
                        2. Make a instructor database which reachable from department heads
                        3. If new instructors will come or some instructors leave, the admin can update the database.



![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/Reviewing%20Course%20InstructorDatabase.png)

User Case Name: Students Database
Actors: System,students
Goal: Keeping the necessary information about the students in the system
Pre-Condition: 
* Students must register to the system 	
Post-Condition: 
Department Heads, deans, coordinators must reach the student database.
Exceptions: 
Students may enter their information incorrectly 
Main Flow: 
	                1. Students must create an account by filling out the questions given during registration.
                        2. The system should store the entered information by creating an updatable database.


![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/Reviewing%20Course%20StudentDatabase.png)

### 3.3. Performance Requirements
### 3.4. Database Requirements

In this project, we will obtain most of the required data from the student affairs office. First, the student data which are the student's personal information, contact information and transcript of student. As students, we need instructor data because coordinators should have the instructors' contact and department information for assigning the control process. To decide course equivalency, instructors will need transcripts of courses of the Çankaya University. Because of this reason, we have to create data of transcript, we will obtain this data from students' affairs office too.
### 3.5. Design Constraints
The Intuitive design of the system will be developed according to the usability topics; visibility of system status, user control and freedom, consistency and standards, efficiency of use, aesthetic and minimalist design, help and documentation and error handling are the focus points to develop a user friendly system.

### 3.6. Software System Attributes
#### 3.6.1. Reliability
The system is intended to be one hundred percent reliable. The system can be updated at any time. This way, reliability is ensured.

#### 3.6.2. Availability
The user will be able to access the system whenever the device has an internet connection.

#### 3.6.3. Security
Not every system user is allowed to access the information in the database. Only authorized users can access documents. The information of the users will not be shared with the third party application. 

#### 3.6.4. Maintainability
The system can be updated taking into account the notifications from the users, but the operation of the system can never be changed. Documents in the system will be removed from the system database at the end of each semester.        	

#### 3.6.5. Portability              
The system will be supported by operating systems on all devices. The project does not require any external hardware. All database records will be processed on this server.In this way, our system will be portable.  	