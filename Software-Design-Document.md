# Software Design Document
## Table of Contents
* [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#1-introduction )
  - [Purpose of Document](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#11-purpose-of-document)
  - [Scope of Document](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#12-scope-of-document)
  - [Definitions, Abbreviations, Acronyms](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#13-definitions-abbreviations-acronyms)
  - [Overview](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#14-overview)
* [Design Consideration](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#2-design-considerations)
  - [Approach](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#21-approach)
  - [Tools Used](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#22-tools-used)
  
* [Architecture](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#3-architecture)
  - [Software Architecture](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#31-software-architecture) 
  - [Hardware Architecture](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#32-hardware-architecture)
* [System Interface](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#4-system-interface)
  - [External System Interface](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#41-external-system-interface)
* [User Interface Design](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#5-user-interface-design)
  - [Register Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#51-register-interfaces)
  - [Login](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#52-login)
  - [Coordinator Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#53-coordinator-interfaces)
  - [Lecturer Interface](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#54-lecturer-interface)
  - [Admin Interface](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#55-admin-interface)
  - [Dean Interface](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#56-dean-interface)
  - [Update Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#57-update-interface)
* [Process Design](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#6-process-design)
  - [Sequence Diagrams](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#61-sequence-diagrams)
    - [Admin Scenario Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#611-admin-scenario-sequence-diagram)
    - [Coordinator Scenario Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#612-coordinator-scenario-sequence-diagram)
    - [Lecturer Scenario Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#613-lecturer-scenario-sequence-diagram)
    - [Dean Scenario Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#614-dean-scenario-sequence-diagram)
    - [Student Scenario Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#615-student-scenario-sequence-diagram)
* [Database Design](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#7-database-design)
  - [Student Information](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#71-student-information)
  - [Coordiantor Information](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#72-coordinator-information)
  - [Dean Information](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#73-dean-information)
  - [Admin](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#74-admin)
  - [Coordinator](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#75-coordinator)
  - [Dean](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#76-dean)
  - [Lecturer](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#77-lecturer)
  - [Course](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#78-course)
  - [Liste](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Design-Document#79-liste)

## 1. Introduction
### 1.1. Purpose of Document
The purpose of this project is manage the student transfer system by using a web-based course transfer automation system for the faculty which will help transfer coordinators manage the course transfer process. Our system aims to prevent the problems of losing documents and forgetting the tasks that need to be done and conduct the student transfer management easier, faster, and safer.

### 1.2. Scope of Document
According to the purpose, this system will be used by students who want to transfer, department coordinators to decide which courses will be checked by instructors and prepare forms for sending to instructors which contain courses that have a similar curriculum with Çankaya University courses and these forms are sent by coordinators to instructors. After these steps, instructors decide on the course equivalency. To perform the decision the system will send a link to the chosen instructors via email. The instructors can reach the system by clicking on the link. End of all processes, the department head checks the forms prepared by the coordinator and accepts or rejects the transfer of students. In conclusion, the scope of our project is students, coordinators, instructors and heads of departments.

### 1.3. Definitions, Abbreviations, Acronyms
### 1.4. Overview
## 2. Design Considerations
### 2.1 Approach
* The transcripts and forms uploaded by the students in the registration section will appear in front of the coordinator.
* The coordinator compares the course syllabus registered in the system with the forms uploaded by the students, and saves the list on the screen for the approval of the dean.
* The dean completes the approval process by examining the information of the student registered in the system by the coordinator.
* After the approval of the dean, the system sends an e-mail to the relevant department lecturers.
* Along with e-mail, lecturers provide access to the system.
* The courses approved by the lecturers are on the dean's page.
* The dean checks and approves the action from the lecturers.
* After the approval of the dean, the curriculum is created for the student.

### 2.2 Tools Used
* The system has many different interfaces for student transfer management system users. It has all the necessary elements to control the application process.
* Microsoft Visual Studio will be used to lay the foundation of our web page.Microsoft Visual Studio is an IDE for Windows with an integrated development environment.
* Ms – SQL will be used to store and update information on our website.Ms-SQL is a database type produced by Microsoft.
* AngularJS will be used so that the information in the web page can be easily integrated into the site. Angular JS is a structural framework for dynamic web applications. It allows the use of HTML as the template language.
* Html, Css and JavaScript will be used for front-end design of the web page.HTML lets you add content to a web page. CSS determines the design, style and layout of web pages. JavaScript manages the behavior of web pages.

## 3. Architecture
### 3.1 Software Architecture
![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/SoftwareArchitecture.png)

### 3.2 Hardware Architecture
![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/HardwareArchitecture.png)

### 3.3 ER Diagram
![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/ER_Diagram.png)

## 4. System Interface

The system utilizes MSSQL 15 for long-term data storage. To provide web pages and communicate with databases, Entity Framework version 6.1 is used. For.NET applications, Entity Framework is an object-relational mapping framework. Object-relational mapping allows object-oriented programming languages to use database queries and operations. The system will come with a SQL definition file that details the initial configuration of the data tables, which will be utilized by the agency's administrator to set up persistent data storage.

### 4.1 External System Interface

The system shall be able to get the departments course curriculum information and the email and personal information of the lecturers in the university from student affairs in order to integrate them into the database of the system.

## 5. Screen Definitions
### 5.1 Register Interfaces
### Student Register 
Students shall be able to register to the system. There are four input areas which for name, surname, e-mail and creating password and a document upload area for students’ transcript for that purpose and a button to register. 

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/StudentRegister.jpeg)

### Register for Coordinator and Department Head
Coordinator and department head shall be able to register to the system. There are four input areas which for name, surname, e-mail and creating password. Also there is a checkbox for choose a title which are coordinator or department head and a button to register.

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/RegisterInterface.jpeg)

### 5.2 Login
Accounts contain a username and a password. There are two input areas for that purpose and a button to log in. Accounts can be created by students, coordinators and the department heads. The logo is shown in the login page top of the input boxes.

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/LoginInterface.jpeg)

### 5.3 Coordinator Interfaces
On the coordinator screen, there is information about the applicant, the transcript of the applicant, and the school curriculum. There is also a panel on the coordinator screen where the departments and departments can select the department heads and send them the relevant courses.

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/CoordinatorInterface.jpeg)

### 5.4 Lecturer Interface
There are 2 courses on the screen of the lecturer, one of which is the course that the applicant student has taken at his/her university and the other is the course that is thought to be similar in our university. As a result of this evaluation, there is also an area where it marks whether it is accepted or not.

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/LecturerInterface.jpeg)

### 5.5 Admin Interface
There are necessary areas where it can perform operations such as making necessary interventions to the system and determining roles.

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/AdminInterface.jpeg)

### 5.6 Dean Interface
The Dean's screen includes the most recently accepted courses and student information. There is also a selection area for the dean to admit the student to the school.

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/AdminInterface.jpeg)

### 5.7 Update Interface
If there is any change in the information entered during registration, there are places to fill in the required fields again and save them.

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/UpdateInterface.jpeg)

## 6. Process Design
### 6.1 Sequence Diagrams
#### 6.1.1 Admin Scenario Sequence Diagram

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/AdminSequence.jpeg)

#### 6.1.2 Coordinator Scenario Sequence Diagram

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/CoordinatorSequence.png)

#### 6.1.3 Lecturer Scenario Sequence Diagram

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/LecturerSequence.png)

#### 6.1.4 Dean Scenario Sequence Diagram

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/DeanSequence.png)

#### 6.1.5 Student Scenario Sequence Diagram

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/blob/main/wiki%20images/StudentSequence.png)

## 7. Database Design
### 7.1 Student Information

| Attribute Name| Type          | Description                  |
| ------------- | ------------- |--------------------------    |
| Student_ID    | AutoField     |Auto generated positive integer id for table entry    |
| email         | nvarchar      |Email address for student user |
| first_name    | nvarchar      |First Name of Student User|
| last_name     | nvarchar      |Last Name of Student User |
| password      | nvarchar      |Password of Student User|
| TC_no         |  int          | Turkish Identification Number of Student User|
| Tel_no        |  int          | Telephone number of Student User|
| transcript    | varchar(max)  | The scanned transcript in pdf format of student user|
| document      | varchar(max)  | The scanned Course Equivalance Opinion Request Form in pdf format of student user|

### 7.2 Coordinator Information

| Attribute Name | Type          | Description                  |
| -------------  | ------------- |--------------------------    |
| Coordinator_ID | AutoField     |Auto generated positive integer id for table entry    |
| email          | nvarchar      |Email address for coordinator user |
| first_name     | nvarchar      |First Name of Coordinator User|
| last_name      | nvarchar      |Last Name of Coordinato User |
| password       | nvarchar      |Password of Coordinator User|
| TC_no          |  int          | Turkish Identification Number of Coordinator User|
| Tel_no         |  int          | Telephone number of Coordinator User|


### 7.3 Dean Information

| Attribute Name | Type          | Description                  |
| -------------  | ------------- |--------------------------    |
| Dean_ID        | AutoField     |Auto generated positive integer id for table entry    |
| email          | nvarchar      |Email address for dean user |
| first_name     | nvarchar      |First Name of dean User|
| last_name      | nvarchar      |Last Name of dean User |
| password       | nvarchar      |Password of dean User|
| TC_no          |  int          | Turkish Identification Number of dean User|
| Tel_no         |  int          | Telephone number of dean User|

### 7.4 Admin

| Attribute Name | Type           | Description                  |
| -------------  | -------------  |--------------------------    |
| Admin_ID       | AutoField      |Auto generated positive integer id for table entry    |
| email          | nvarchar       |Email address for dean user |
| first_name     | nvarchar       |First Name of admin User|
| last_name      | nvarchar       |Last Name of admin User |
| password       | nvarchar       |Password of admin User|
| Dean_ID        | ForeignKey(id) |Foreign Key to Dean Information table    |
| Coordinator_ID | ForeignKey(id) |Foreign Key to Coordinator Information table    |
| Student_ID     | ForeignKey(id) |Foreign Key to Student Information table    |
| Lecturer_ID    | ForeignKey(id) |Foreign Key to Lecturer table    |

### 7.5 Coordinator 

| Attribute Name | Type           | Description                  |
| -------------  | -------------  |--------------------------    |
| Coordinator_ID | ForeignKey(id) |Foreign Key to Coordinator Information table    |
| Student_ID     | ForeignKey(id) |Foreign Key to Student Information table    |
| Course_ID      | ForeignKey(id) |Foreign Key to Course table    |
| Liste_ID       | ForeignKey(id) |Foreign Key to Liste table    |
| Student_Status | Boolean        |Status of the Course List Status|

### 7.6 Dean 

| Attribute Name | Type           | Description                  |
| -------------  | -------------  |--------------------------    |
| Dean_ID        | ForeignKey(id) |Foreign Key to Dean Information table    |
| Student_ID     | ForeignKey(id) |Foreign Key to Student Information table    |
| Liste_ID       | ForeignKey(id) |Foreign Key to Liste table    |
| Approve_List   | Boolean        |Approve or Rejection status of the Course List |

### 7.7 Lecturer

| Attribute Name | Type           | Description                  |
| -------------  | -------------  |--------------------------    |
| Lecturer_ID    | AutoField      |Auto generated positive integer id for table entry    |
| email          | nvarchar       |Email address for dean user |
| first_name     | nvarchar       |First Name of lecturer User|
| last_name      | nvarchar       |Last Name of lecturer User |
| department     | nvarchar       |Department  of lecturer User |
| Student_ID     | ForeignKey(id) |Foreign Key to Student Information table    |
| Course_ID      | ForeignKey(id) |Foreign Key to Course table    |
| Liste_ID       | ForeignKey(id) |Foreign Key to Liste table    |
| Approve_Request| Boolean        |Approve or Rejection status of the Requested Course |

### 7.8 Course 

| Attribute Name | Type           | Description                  |
| -------------  | -------------  |--------------------------    |
| Course_ID      | AutoField      |Auto generated positive integer id for table entry    |
| department     | nvarchar       |deaprtment information for course schedule |
| Course_Code    | nvarchar       |Course code information|
| Course_Name    | nvarchar       |Course name information|
| Course_Type    | nvarchar       |Course type information |
| Course_Duration| nvarchar       |Course duration information    |
| Local_Credit   | int            |Course local credit information|
| AKTS           | int            |Course European Credit Accumulation and Transfer System information|

### 7.9 liste

| Attribute Name | Type           | Description                  |
| -------------  | -------------  |--------------------------    |
| Liste_ID       | AutoField      |Auto generated positive integer id for table entry    |
| department     | nvarchar       |deaprtment information for course schedule |
| Course_Code    | nvarchar       |Course code information|
| Local_Credit   | int            |Course local credit information|

