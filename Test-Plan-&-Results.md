<br />1. INTRODUCTION<br />
<br />1.1 Version Control<br />

| Version No | Description of Changes| Date|
| -------------  | -------------  |--------------------------    |
| 1.0        | First Version |April 1, 2022    |

1.2 Overview<br />
The use case of Student Transfer Management System for Engineering Faculty has Coordinator, Student, Instructor and 
admin users which had been determined in SRS document. GUI’s of every user mode will be tested.<br />
<br />1.3 Scope<br />
This document encapsulates the test plan of the use cases, test design specifications and the test cases correspond to test 
plan.<br />
<br />1.4 Terminology<br />
|Acronym|Definition|
| --  | -------------  |
|GUI  |Graphical User Interface (GUI)

<br />2. FEATURES TO BE TESTED<br />
This section lists and gives a brief description of all the major features to be tested. For each major feature there 
will be a Test Design Specification added at the end of this document.

<br />2.1 Graphical User Interface (GUI)<br />
In project, graphical user interface components are used. GUI contains all buttons, drop-down lists and charts. We 
used different GUI’s for each user mode.

<br />3. ITEM PASS/FAIL CRITERIA<br />
<br />3.1Exit Criteria<br />
• 100% of the test cases are executed<br />
• 99.9% of the test cases passed<br />
• All High and Medium Priority test cases passed
<br />

4. REFERENCES

[1] Group P202112_SRS, February 15 , 2022

5. TEST DESIGN SPECIFICATIONS

5.1Graphical User Interface (GUI)

5.1.1 Subfeatures to be tested

5.1.1.1 Interface

5.1.1.1.1 Register Button

  Student can select the register button. If Register Button is selected, the student will fill information about 
him/herself.

5.1.1.1.2 Upload Document

  Student shall be able to upload his/her transcript and coer form document to the system.

5.1.1.1.3 Signup Button

  Student can select the signup button and enter the system

5.1.1.1.4 Admin Role Assignment Drop Down List

  Admin user shall be able to select a role from the drop down list.

5.1.1.1.5 Student List Edit Button

  User shall be able to select the edit button after clicking coordinator page will be 
displayed.

5.1.1.1.6 Curriculum Drop Down List

  User shall be able to select a department to view the curriculum.

5.1.1.1.7Coordinator Save Button

  User shall be able to click the save button to safe the information.
 
5.1.1.1.8Student List Page Button

  User shall be able to select the student list page button to return to the student list page. 

5.1.1.1.9Approve / Reject Button

  User shall be able to select Approve or Reject to confirm the information.


5.1.2 Test Cases


|TC ID|Requirements |Priority | Scenario Description|
| --  | ---------   | ------- | ------------------- |
|RB_BTN.01|   | L | Select “REGISTER” button. After selecting, register page will be displayed.|


|TC ID|Requirements |Priority | Scenario Description|
| --  | ---------   | ------- | ------------------- |
|UL_BTN.02|   | H | Select “Upload” button. After selecting, a field do upload a pdf document will be displayed.|

|TC ID|Requirements |Priority | Scenario Description|
| --  | ---------   | ------- | ------------------- |
|UARADDL_BTN.03|   | H | Select “Admin Role Assignment Drop Down List” button. After Selecting shall be able to select a role from the drop down list.|

|TC ID|Requirements |Priority | Scenario Description|
| --  | ---------   | ------- | ------------------- |
|SLEB_BTN.04|   | H | Select “Student list Edit Button” button. After selecting, the edit button coordinator page will be displayed|

|TC ID|Requirements |Priority | Scenario Description|
| --  | ---------   | ------- | ------------------- |
|CDDL_BTN.05|   | H | Select “Curriculum Drop Down List” button. After selecting, correspondent syllabus will be displayed.|

|TC ID|Requirements |Priority | Scenario Description|
| --  | ---------   | ------- | ------------------- |
|CSB_BTN.06|   | H | Select “Coordinator Save Button” button. After selecting, iformation will be saved in the system.|

|TC ID|Requirements |Priority | Scenario Description|
| --  | ---------   | ------- | ------------------- |
|SLPB_BTN.07|   | H | Select “Student List Page Button” button. After selecting, Student list page will be displayed.|

|TC ID|Requirements |Priority | Scenario Description|
| --  | ---------   | ------- | ------------------- |
|AR_BTN.08|   | H | Select “Approve / Reject” button. After selecting, information will be marked as approved or reject|

5.2 Pages

5.2.1 Subfeatures to be tested

5.2.1.1 Register Page
To register an user to system.

5.2.1.2 Login Page
To Login to the system

5.2.1.3 Admin Page
Admin can update an Users Role.

5.2.1.4 Student List Page
Students registered to the system will be listed to be edited on this page. 

5.2.1.5 Coordinator Page
Coordinator will be able to view the students information and document and fill in the table with information about 
courses and assign lecturers to review these information.

5.2.1.6 Lecturer Page
Lecturer will be able to view the student information and document and decide whether to reject or approve the 
request.

|TC ID|Requirements |Priority | Scenario Description|
| --  | ---------   | ------- | ------------------- |
|P_REG.01|   | M | User will enter his/her information to register.|

|TC ID|Requirements |Priority | Scenario Description|
| --  | ---------   | ------- | ------------------- |
|P_LGN.02|   | M |User will enter email and password to Login.|
 
|TC ID|Requirements |Priority | Scenario Description|
| --  | ---------   | ------- | ------------------- |
|P_AP.03|   | M |User can update the roles of the users in the system.|

|TC ID|Requirements |Priority | Scenario Description|
| --  | ---------   | ------- | ------------------- |
|P_STL.04|   | M |Students registered to the system will be listed to be edited on this page.|

|TC ID|Requirements |Priority | Scenario Description|
| --  | ---------   | ------- | ------------------- |
|P_CORD.05|   | M |Coordinator will be able to view the students information and document and fill in the table with information about courses and assign lecturers to review these information.Students registered to the system will be listed to be edited on this page. |

|TC ID|Requirements |Priority | Scenario Description|
| --  | ---------   | ------- | ------------------- |
|P_LEC.05|   | M |Lecturer will be able to view the student information and document and decide whether to reject or approve the request|

6. Detailed Test Cases

6.1 RB_BTN.01
|TC_ID RB_BTN.01|Purpose Starts register page correctly.|
| --  | ---------   |
|Requirements |Priority Low|
|Estimated Time Needed|30 Sec.|
|Dependency| The program is executed.|
|Setup| The program should install on the computer.|
|Procedure |[A01] Select “Register” button from main menu.|
| |[V01] Register page will be displayed on the screen.|
|Cleanup |Go back to previous page|

6.2 UL_BTN.02
|TC_ID| UL_BTN.02|
| --  | ---------   |
|Purpose| Upload Document|
|Requirements|Priority High|
|Estimated Time Needed |30 Sec.|
|Dependency| The program is executed.|
|Setup |The program should install on the computer.|
|Procedure| [A01] Select “Upload” button |
| | [V01] Upload process will be started.|
|Cleanup| Go back to previous page|

6.3 ARADDL_BTN.03
|TC_ID| ARADDL_BTN.03|
| --  | ---------   |
|Purpose| Select User Role|
|Requirements|Priority High|
|Estimated Time Needed|2 Minutes|
|Dependency| -|
|Setup |An admin user should be created.|
|Procedure| [A01] Select A user from the drop down list|
| |[A02] Update the user role|
|Cleanup| Exit|

6.3 ARADDL_BTN.03
|TC_ID| ARADDL_BTN.03|
| --  | ---------   |
|Purpose| Select User Role|
|Requirements|Priority High|
|Estimated Time Needed|2 Minutes|
|Dependency| -|
|Setup |An admin user should be created.|
|Procedure| [A01] Select A user from the drop down list|
| |[A02] Update the user role|
|Cleanup| Exit|

6.4 SELB_BTN.04
|TC_ID| SELB_BTN.04|
| --  | ---------   |
|Purpose| Select Student List Edit Button|
|Requirements|Priority High|
|Estimated Time Needed|2 Minutes|
|Dependency| -|
|Setup |An coordinator user should be created.|
|Procedure| [A01] Press student list button edit button|
| |[A02] Navigate to the coordinator page|
|Cleanup| Go back to previous page|

6.5 CDDL_BTN.05
|TC_ID| CDDL_BTN.05|
| --  | ---------   |
|Purpose| Select a curriculum from the dropdown list|
|Requirements|Priority High|
|Estimated Time Needed|1 Minute|
|Dependency| Coordinator should login the system.|
|Setup |An coordinator user should be created.|
|Procedure| [A01] Select “Curriculum” Drop Down List in the Coordinator menu|
|   | [V01] Selected syllabus will be displayed|
|Cleanup| -|

6.6 CSB_BTN.06
|TC_ID| CSB_BTN.06|
| --  | ---------   |
|Purpose| Save information filled by coordinator to the system.|
|Requirements|Priority High|
|Estimated Time Needed|1 Minute|
|Dependency| Coordinator should login the system.|
|Setup |An coordinator user should be created.|
|Procedure| A01] Select “Save” button in the Coordinator menu.|
|  |[V01] Information will be saved to system|
|Cleanup| -|

6.7 P_AP.03
|TC_ID| P_AP.03|
| --  | ---------   |
|Purpose|Admin page to assign User Roles|
|Requirements|Priority medium|
|Estimated Time Needed|2 Minute|
|Dependency| Update button in the admin menu should be selected.|
|Setup |An admin user should be created|
|Procedure| [A01] Enter admin’s updated information.|
| |[V01] Admin information will be updated.|
|Cleanup| Go back to previous page|

6.8 P_STL.04
|TC_ID| P_APP.01|
| --  | ---------   |
|Purpose|Student List Page|
|Requirements|Priority high|
|Estimated Time Needed|2 Minute|
|Dependency| An Coordinator should be registered.|
|Setup |An coordinator user should be created|
|Procedure| [A01] Select Student name to edit from the list|
| | [A02] Click “edit”|
|  |[V01] Navigate to coordinator page |
|Cleanup| Go back to previous page|

6.9 P_CORD.05
|TC_ID| P_CORD.05|
| --  | ---------   |
|Purpose|Coordinator Page.|
|Requirements|Priority high|
|Estimated Time Needed|2 Minute|
|Dependency| A coordinator should be registered.|
|Setup |A coordinator and student user should be created.|
|Procedure| [A01] Select curriculum.|
| |[A02] Fill Student Information List|
|  | [V01] Application will be accepted.|
|Cleanup| Go back to previous page|

6.10 P_LEC.06
|TC_ID| P_LEC.06|
| --  | ---------   |
|Purpose|Lecturer Page.|
|Requirements|Priority medium|
|Estimated Time Needed|2 Minute|
|Dependency| A lecturer should be registered.|
|Setup |A lecturer and student user should be created.|
|Procedure| [A01] review student information|
| |[A02] Select “approve or Reject”|
|  | [V01] Student information will be updated.|
|Cleanup| Go back to previous page|

7 Test Results

|TC_ID| Priority|Date Run| Explanation|
|-----|---------|-------|-------------|
|RB_BTN.01| Low|25.05.2022| Pass|
|UL_BTN.02| High|25.05.2022| Pass|
|ARADDL_BTN.03| High|25.05.2022| Pass|
|SELB_BTN.04| High|25.05.2022| Pass|
|RCDDL_BTN.05| High|25.05.2022| Pass|
|CSB_BTN.06| High|25.05.2022| Pass|
|P_AP.03| Medium|25.05.2022| Pass|
|P_APP.01| High|25.05.2022| Pass|
|P_CORD.05| High|25.05.2022| Pass|
|P_LEC.06| Medium|25.05.2022| Pass|

7.1 Summery

|Priority| Numbers of TC’s|Executed| Passed|
|-----|---------|-------|-------------|
|High| 7|7| 7|
|Medium| 2|2| 2|
|Low| 1|1| 1|
|Total| 10|10| 10|


