## Chapter 1

# Introduction


### 1.1  Purpose

This SRS Document contains the complete software requirements for the Online Student Information Management
System. It describes the system design and architectural design along with the details that are needed to
implement the system. It provides the visibility in the design and provides information and guidance needed
for software support. It is a new, reliable and fast student management software that will help you with your
daily student management routines along with calculating final grades, managing assignments, attendance and
paperwork.

### 1.2 Intended Audience

This document is prepared for
* Developers
* Project Manager
* QA/QC Engineers
* Investor
* Marketing Department

### 1.3 Intended Use

* **Developers**:
Developers can use this SRS to easily understand what’s the project about, parts that require more
focus, which part to improve and find if any new scope or functionality can be added for further upgrade.

* **Project Manager**:
Project managers can use this SRS to fully understand the project and keep track of the development
or testing phase until it is delivered.

* **QA/QC Engineers**:
QA/QC Engineers can use this SRS to test the system based on the requirements specified in the SRS.

* **Investor**:
This SRS can help Investors to understand the unique system functionality and make decisions.

* **Marketing Department**:
Marketing department can use this SRS to get an idea about what they are going to promote and what
are the features of this project and how this features will help the clients or users.

### 1.4 Product Scope
This web application is built for teachers and students. It will be built from scratch and contain features that
will ease up the day to day academic tasks and management for the users.
The basic scopes of this web application are as follows:
1. To cater to all types of courses offered by the administration of the university to the students.
2. To facilitate students and instructors with suitable interface for detailed view of courses and other details
regarding course.
3. To facilitate editing option to users. Users can retrieve student information from database.
4. To enable an option to store information about students.
5. To enable teachers to upload lectures and course materials in the server.
6. To facilitate tracking attendance and keeping it in a database.
7. To cater automated result calculation system based on the marks for every course.
8. To facilitate an online bill payment system for students.
9. To facilitate notice board for students in terms of departments and sections.

### 1.5 Risk Definition

1. For unstable network connection, inputting marks, tracking attendance, file uploading can be disrupted.
2. Too many server request is not controllable for the server.
3. Too much user at a same time can cause server traffic.

## Chapter 2

# Overall Description

We are going to build a web based application that will provide help to the users who are basically teachers
or students of same institution. It will be a common platform for the teacher and students to provide support
and take help.

### 2.1 User Classes and Characteristics

* User can be a university student.
* User can be a university professor.
* User can be a member of admin panel of the university.

### 2.2 User Needs
University teachers, students and authority will be using this application. If the teachers need to assign some
works to the students, track attendance, bring up the previous record of the students, save or pull information
of students, upload lecture materials and lecture they will find this web application useful. If they also need
the contact information, they can access it from the database. The students will find it useful as the entire
course timeline is organised and they can easily access them in a single place. They can also keep track of
their marks of previous examinations, courses. The admin panel or the university authority can check up on
the summary of data here at a glance. They can circulate necessary information in the notice board if needed.
Because of this being a web application, everyone can access it from any device, anytime at their sweet will.
This platform will be a domain where the teachers, students and admin can have help to run the organization
in an organised manner.

### 2.3 Operating Environment
Operating environment for the Student Information Management System is as listed below:
* Operating system: Any kind of OS which supports web browsing.
* Database: PostgreSQL.
* Platform: Python, Django Framework.

### 2.4 Constraints
* We have to develop the application in Python language using Django framework.
* The developed system must work in the client’s operating environment, which is Windows and mobile phone.
* The type of web pages should be responsive.
* This problem must be solved in 3 months with the given amount.
* User’s current training/education level must be given.

### 2.5 Assumptions
* Users can read and write English.
* Users have internet connection.
* The users have latest smart phone/tab/computer.
* Users are familiar with web browsing and can interact with website.
* Proper browser should be used for the web app.
* Users have some basic ideas of operating this kind of app.

## Chapter 3
# Requirements
### 3.1 Functional Requirements

1. **As a** user\
**I want to** change my password\
**So that,** I can keep my account secure.
*  **Confirmation/Acceptance:**\
-Open the profile tab\
-Click on Setting\
-Click on ChangePassword\
-Enter the new password\
-Enter the old password\
-Click on Save

**(a) Success:** \
-Congratulations!\
your password has been changed. Thanks!” - pop up will show.

**(b) Failure:** \
-Old password may not match with the given password [now], show error: Please provide your old
password correctly.\
-New password is less than 6 digits, show error: Password must include at least 6 digits time.\
-Any field left blank, show error: All the fields must be filled up.

2. **As a** user\
**I want to** login into my account.\
**So that,** I utilize the features of the web application.
* **Confirmation/Acceptance:** \
–Open the URL\
–Enter the new password\
–Enter the old password\
–Click on Login
 **(a) Success:** \
-Valid user Logged in and referred to the home page!\
-’Remember me’ ticked - store cookie/automatic login next time.\
-’Remember me’ not ticked - force login next time.\
**(b) Failure:** \
-"Username in wrong format".\
-"Unrecognized username, please try again".\
-"Incorrect password, please try again".\
-"Service unavailable, please try again".

### 3.1.1 Student Perspective

1. **As a** student\
**I want to** check my numbers for the ongoing semester\
**So that,** I can keep track of my performance.

* **Confirmation/Acceptance**: \
–Open the homepage\
–Click on "Current Exam Marks" tab\
–Choose a particular course\
–Students can then view the current exam marks of particular course

2. **As a** student\
**I want to** check all previous courses offered by university\
**So that,** I can keep track of my CGPA.
* **Confirmation/Acceptance**: \
–Open the homepage\
–Click on "Course History" tab\
–Students can then view the read only version of the names and corresponding result of all the previous courses along with CGPA on top of the page.

3. **As a** student\
**I want to** check my personal information\
**So that,** I can keep my profile up to date.

* **Confirmation/Acceptance**: \
–Open the homepage\
–Click on "Profile" tab\
–Students can then view the previously saved version of their profile.\
–Student can also update their personal information.

4. **As a** student\
**I want to** check my attendance summary\
**So that,** I can keep track of the attendance percentage.

* **Confirmation/Acceptance**: \
–Open the homepage \
–Click on "Attendance Summary" tab \
–Choose a particular course \
–Students can then view the read only version of their attendance summary of particular course.

5. **As a** student \
**I want to** check the notice board \
**So that,** I can be aware of upcoming programs.

* **Confirmation/Acceptance:** \
–Open the homepage\
–Click on "Notices" tab\
–Students can then view the notices offered by authority.

6. **As a** student\
**I want to** pay my bills online \
**So that,** I can be able to pay my due in time.

* **Confirmation/Acceptance:** \
–Open the profile tab \
–Click on "Bill and Payment" tab \
–Click on Bill Details \
–Students can view if any payment is due and pay them online. \
–Click on "Pay online" option. \
–Choose the payment method - Visa/Master Card/PayPal/Tcash.\
–Fill up the required account details.\
–Click on "Pay".

**(a) Success**: \
-Congratulations! \
your bill has been paid successfully. Thanks!” - pop up will show.

**(b) Failure:**
-"Insufficient balance, please try again later". \
-"Card has been expired, try again with different account". \
-"Incorrect credentials, please try again". \
-"Service unavailable, please try again".

### 3.1.2 Teacher Perspective

1. **As a** teacher\
**I want to** check all the courses that I am taking in the ongoing semester\
**So that,** I can keep track of my courses.

* **Confirmation/Acceptance**: \
–Open the homepage\
–Click on "Courses" tab\
–Choose the batch.\
–Teachers can then view the courses that they are taking in the ongoing semester.


2. **As a** teacher\
**I want to** edit the exam marks\
**So that,** I can upload marks of recently given examination.

* **Confirmation/Acceptance**:\
–Open the homepage\
–Click on "Courses" tab\
–Choose the batch.\
–Teachers can then view the courses that they are taking in the ongoing semester.\
–Choose the course\
–Choose the preset exam name\
–Put marks beside the roll number of every students\
–Click on save.

**(a) Success:** \
-Exam marks have been updated. Thanks!” - pop up will show.

**(b) Failure:** \
-"Service unavailable, please try again".


3. **As a** teacher\
**I want to** retrieve information of a student\
**So that,** I can contact easily.

* **Confirmation/Acceptance**:\
–Open the homepage\
–Click on "Courses" tab\
–Choose the "students" option.\
–Choose the batch and section.\
–Teachers can then view the about part of students.


4. **As a** teacher\
**I want to** upload course materials\
**So that,** I can keep the students up to date with the curriculum.


* **Confirmation/Acceptance**:\
–Open the homepage\
–Click on "Courses" tab\
–Choose the batch.\
–Teachers can then view the courses that they are taking in the ongoing semester.\
–Choose the course\
–Choose the date\
–Select the lecture material to be uploaded\
–Click on upload.

**(a) Success:** \
-Attachment has been uploaded. Thanks!” - pop up will show.

**(b) Failure:** \
-"Service unavailable, please try again".

5. **As a** teacher\
**I want to** update the attendance for a day\
**So that,** I can keep track of the students being present in the class.

* **Confirmation/Acceptance**:\
–Open the homepage\\
–Click on "Courses" tab
–Choose a particular course.\
–Choose the batch and section.\
–Mark the students those are present in the class.\
–Click on save.

### 3.1.3 Admin/Authority Perspective

1. **As an** admin\
**I want to** retrieve information of a student\
**So that,** I can contact easily.

* **Confirmation/Acceptance**:\
–Open the homepage\
–Click on "Courses" tab\
–Choose the "students" option.\
–Choose the batch and section.\
–Admin can then view the about part of students.


2. **As an** admin\
**I want to** update the notice board\
**So that,** I can circulate information to the students.

* **Confirmation/Acceptance**:\
–Open the homepage\
–Click on "Notices" tab\
–Click on "new notice" option.\
–Edit the notice field\
–Click on save.

3. **As an** admin\
**I want to** check the result of students\
**So that,** I can take decisions carefully for the students.

* **Confirmation/Acceptance**:\
–Open the homepage\
–Click on "Results" tab\
–Choose a batch and subject.\
–Click "submit".\
–Admin will then be able to view the result of a particular batch in that chosen subject.

### 3.2 Non Functional Requirements
**Performance Requirement:**\
The requirements in this section provide a detailed specification of the user interaction with the software
and measurements placed on the system performance.
* The system must not accumulate high numbers of users without any fault.
* Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.
* All of the provided information by the system must be accurate, reliable and trustworthy to the users.
* If the system loses the connection to the Internet, the user should be informed. 

**Safety Requirements:**
* To ensure no data is lost in case the user decides to change devices or if the user’s device is extensively damaged all data will be stored in cloud storage.

**Security Requirements:**
* The Application shall not grant access to an unauthorized user and the Application shall not communicate with any other devices or servers while in use by the user.
* System will use secure database.

**Error Handling:**
* OS must handle expected or non-expected errors in ways that prevent loss in information and long down
time period.

# Appendices
# Appendix A
# Glossary

**SRS:** A software requirements specification (SRS) is a description of a software system to be developed. The
software requirements specification lays out functional and non-functional requirements, and it may include a
set of use cases that describe user interactions that the software must provide to the user for perfect interaction.


**Framework:** A framework is a platform for developing software applications. It provides a foundation on
which software developers can build programs for a specific platform.


**Proprietary:** Owned by that particular company/person etc.