# What is this section for?

This page is about Iteration 3. It will be covering all the disciplines related to UPD

# Index

* [Requirements](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-3%E2%80%90Assignation-of-members-to-a-course#requirements)
* [Analysis](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-3%E2%80%90Assignation-of-members-to-a-course#analysis)
* [Design](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-3%E2%80%90Assignation-of-members-to-a-course#design)
* [Implementation](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-3%E2%80%90Assignation-of-members-to-a-course#implementation)
* [Testing](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-3%E2%80%90Assignation-of-members-to-a-course#testing)

# Requirements

Done by Miguel Ángel, Manuel and Dilan. ![Static Badge](https://img.shields.io/badge/Group%20B-Requirements-blue)

The main requirement for this iteration corresponds to MNGR.FR13 and SRV.FR13: Assigning a member of the educative community to a course. The user will do the whole operation using a User Interface, and the server will do the corresponding processes after sending a feedback message.

# Analysis
Done by Miguel Ángel, Manuel and Dilan. ![Static Badge](https://img.shields.io/badge/Group%20B-Analysis-green)

![Static Analysis Diagram](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/96320400/8970345b-7c08-40ad-ad3a-11cfb27a703b)

# Design
Done by Helena and Aymina. ![Static Badge](https://img.shields.io/badge/Group%20C-Design-yellow)

Old version:
![image](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/114600817/97b50de5-b716-4632-9794-39d249727ece)

**Take a look at the [changes](#note) made**

# Implementation
Done by Helena and Aymina. ![Static Badge](https://img.shields.io/badge/Group%20C-Implementation-red)

| Class | Version |
| ----- | ------- |
| UI_AssignToCourse | 0.1.0 |
| Control_Assignment | 0.1.0 |
| Course | 0.1.0 |
| Member | 0.1.0 |
| Member_Types | 0.1.0 |
| Assignment_Communicator | 0.1.0 |
| Server_Assignment_Communicator | 0.1.0 |
| Assignment | 0.1.0 |
| Assignment_Server_DAO | 0.1.0 |
| Broker | 0.2.0 |

Helped by the use of code Autogeneration, we forward-engineered the diagrams from Visual Paradigm to the Eclipse project.

# Testing
Done by Lucia and Elena. ![Static Badge](https://img.shields.io/badge/Group%20A-Testing-purple)

Not done.

## Changes made

>[!NOTE]
>In [Emergency Meeting 2](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Meeting-Emergency-2) We changed our initial approach for the diagrams, as now we have realized we need to have separate diagrams for the client and server systems.

New version:
![Assign member to a course - Client Design model](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/127752570/e2a09689-4583-41f9-a3d2-5e4c23c254e7)
![Assign member to a course - Server Design model](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/127752570/30969366-85a2-4327-a78d-b73cdb4c9dbd)
