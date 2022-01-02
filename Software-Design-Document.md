# Software Design Document
## Table of Contents
* [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#1-introduction )
  - [Purpose of Document](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#11-purpose-of-document)
  - [Scope of Document](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#12-scope-of-document)
  - [Definitions, Abbreviations, Acronyms](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#13-definitions-abbreviations-acronyms)
  - [Overview](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#14-references)
* [Design Consideration](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#2-overall-description)
  - [Approach](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#21-product-description)
  - [Tools Used](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#211-system-interfaces)
  - [Constraints](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#212-user-interfaces)
  - [Assumptions and Dependencies](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#213-hardware-interfaces)
* [Architecture](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#3-specific-requirements)
  - [Software Architecture](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#31-external-interfaces) 
  - [Hardware Architecture](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
* [System Interface](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#3-specific-requirements)
  - [External System Interface](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
* [User Interface Design](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#3-specific-requirements)
  - [Register Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
  - [Login](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
  - [Coordinator Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
  - [Lecturer Interface](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
  - [Admin Interface](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
  - [Dean Interface](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
  - [Update Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
* [Process Design](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#3-specific-requirements)
  - [Sequence Diagrams](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
    - [Admin Scenario Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
    - [Coordinator Scenario Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
    - [Lecturer Scenario Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
    - [Dean Scenario Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
    - [Student Scenario Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
* [Database Design](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#3-specific-requirements)
  - [Student Information](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
  - [Coordiantor Information](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
  - [Dean Information](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
  - [Admin](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
  - [Coordinator](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
  - [Dean](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
  - [Lecturer](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
  - [Course](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)
  - [Liste](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Student-Transfer-Management-System-for-Engineering-Faculty/wiki/Software-Requirements-Specification#32-functional-requirements)

## 1. Introduction
### 1.1. Purpose of Document
### 1.2. Scope of Document
### 1.3. Definitions, Abbreviations, Acronyms
### 1.4. Overview
## 2. Design Considerations
### 2.1 Approach
### 2.2 Tools Used
### 2.3 Constraints
### 2.4 Assumptions and Dependencies
## 3. Architecture
### 3.1 Software Architecture
### 3.2 Hardware Architecture
## 4. System Interface
### 4.1 External System Interface
## 5. User Interface Design
### 5.2 Register Interfaces
### 5.3 Login
### 5.4 Coordinator Interfaces
### 5.5 Lecturer Interface
### 5.6 Admin Interface
### 5.7 Dean Interface
### 5.8 Update Interface
## 6. Process Design
### 6.1 Sequence Diagrams
#### 6.1.1 Admin Scenario Sequence Diagram
#### 6.1.2 Coordinator Scenario Sequence Diagram
#### 6.1.3 Lecturer Scenario Sequence Diagram
#### 6.1.4 Dean Scenario Sequence Diagram
#### 6.1.5 Student Scenario Sequence Diagram
## 7. Database Design
### 7.1 Student Information
### 7.2 Coordinator Information
### 7.3 Dean Information
### 7.4 Admin
### 7.5 Coordinator 
### 7.6 Dean 
### 7.7 Lecturer
### 7.8 Course 
### 7.9 liste