## What is this section for?

This page is dedicated to advancements made on the Iteration 0 on the "Attendance" Project. This Iteration is related to the Inception Phase of the Software Development Methodology UDP (Unified Development Process), consisting on defining the System's life cycle goals, that is, a Project Plan.

## Index

* [ The need for an approach](#the-need-for-an-approach)

* [ Let in the Requirements!](#let-in-the-requirements)

* [ Let in the Use Cases!](#let-in-the-use-cases)

* [ Simply Prioritize](#simply-prioritize)

* [ Estimated Efforts](#Estimated-Efforts)

* [ UDP Distribution ](#UDP-Distribution)

* [ Project Cost](#Project-Cost)

* [ Project Calendar](#Project-Calendar)

* [ Assumptions Made ](#Assumptions-Made)

## 1. The need for an approach

Before extracting any valuable requirements from the project instructions, we need a way to organize the structure of the system (Or how some team members like to call it, the "Puzzle made of Puzzles").

We defined up to 3 kinds of systems for the application:

>- Event Organizers
>- Attendees
>- Administrative Staff (managers)
>- Server system.

Each system will have one or many modules inside it, each of which satisfy certain needs relevant for every type of user. We find three different modules for our project:

>- Organizer: Defines the capability of organizing events and configuring them.
>- Attendee: Defines the capability of interacting with existing events.
>- Manager: Defines the capability of organizing members of the Educative community and generate general activity reports.

## 2. Let in the Requirements!

Once our approach is defined, we can identify the different requirements the systems must satisfy.  
The numbering of the requirements 

### 2.1 Organizer System:
>- ORG.FR.1- Add – Delete – Edit – Display – Plan an event.
>- ORG.FR.2- Collect attendance to an event.
>- ORG.FR.3- Generate certificates of attendance.
>- ORG.FR.4- Create Event Quality surveys.
>- ORG.FR.5- Manage organizer queries.
>- ORG.FR.6- Consult event in the attendee's calendar.
>- ORG.FR.7- Add event to the attendee's calendar.
>- ORG.FR.8- Register Attendance for an event.
>- ORG.FR.9- Evaluate event.
>- ORG.FR.10- Request attendance certificate for an event.
>- ORG.FR.11- Request an attendance certificate for attending a set of events.
>- ORG.FR.12- Perform atendee queries.

### 2.2 Attendee System:

>- ATT.FR.6- Consult event in the attendee's calendar.
>- ATT.FR.7- Add event to the attendee's calendar.
>- ATT.FR.8- Register Attendance for an event.
>- ATT.FR.9- Evaluate event.
>- ATT.FR.10- Request attendance certificate for an event.
>- ATT.FR.11- Request an attendance certificate for attending a set of events.
>- ATT.FR.12- Perform atendee queries.

### 2.3 Manager System:

>- MAN.FR.6- Consult event in the attendee's calendar.
>- MAN.FR.7- Add event to the attendee's calendar.
>- MAN.FR.8- Register Attendance for an event.
>- MAN.FR.9- Evaluate event.
>- MAN.FR.10- Request attendance certificate for an event.
>- MAN.FR.11- Request an attendance certificate for attending a set of events.
>- MAN.FR.12- Perform atendee queries.
>- MAN.FR 13- Assign student of the educative community to a course.
>- MAN.FR.14- Assign teacher to a course.
>- MAN.FR.15- Generate reports of organizational activity.
>- MAN.FR.16- Generate reports on the attendance activity.
>- MAN.FR.17- Generate reports on the results of quality.


### 2.4 Server System:
>- SERV.FR.1- Add – Delete – Edit – Display – Plan an event.
>- SERV.FR.2- Collect attendance to an event.
>- SERV.FR.3- Generate certificates of attendance.
>- SERV.FR.4- Create Event Quality surveys.
>- SERV.FR.5- Manage organizer queries.
>- SERV.FR.6- Consult event in the attendee's calendar.
>- SERV.FR.7- Add event to the attendee's calendar.
>- SERV.FR.8- Register Attendance for an event.
>- SERV.FR.9- Evaluate event.
>- SERV.FR.10- Request attendance certificate for an event.
>- SERV.FR.11- Request an attendance certificate for attending a set of events.
>- SERV.FR.12- Manage atendee queries.
>- SERV.FR.13- Assign student of the educative community to a course.
>- SERV.FR.14- Assign teacher to a course.
>- SERV.FR.15- Generate reports of organizational activity.
>- SERV.FR.16- Generate reports on the attendance activity.
>- SERV.FR.17- Generate reports on the results of quality.



## Let in the Use Cases!

First we need to define our use cases:

>- UC.1- (ORG.FR.1 and SER.FR.1)- Add – Delete – Edit – Display – Plan an event.
>- UC.2- (ORG.FR.2 and SER.FR.2)- Collect attendance to an event.
>- UC.3- (ORG.FR.3 and SER.FR.3)- Generate certificates of attendance.
>- UC.4- (ORG.FR.4 and SER.FR.4)- Create Event Quality surveys.
>- UC.5- (ORG.FR.5 and SER.FR.5)- Manage organizer queries.
>- UC.6- (ORG.FR.6, ATT.FR.6, MAN.FR.6, and SER.FR.6)- Consult event in the attendee's calendar.
>- UC.7- (ORG.FR.7, ATT.FR.7, MAN.FR.7, and SER.FR.7)- Add event to the attendee's calendar.
>- UC.8- (ORG.FR.8, ATT.FR.8, MAN.FR.8, and SER.FR.8)- Register Attendance for an event.
>- UC.9- (ORG.FR.9, ATT.FR.9, MAN.FR.9, and SER.FR.9)- Evaluate event.
>- UC.10- (ORG.FR.10, ATT.FR.10, MAN.FR.10, and SER.FR.10)- Request attendance certificate for an event.
>- UC.11- (ORG.FR.11, ATT.FR.11, MAN.FR.11, and SER.FR.11)- Request an attendance certificate for attending a set of events.
>- UC.12- (ORG.FR.12, ATT.FR.12, MAN.FR.12, and SER.FR.12)- Manage atendee queries.
>- UC.13- (MAN.FR.13 & MAN.FR.14 and SER.FR.13 & SER.FR.14)- Assign member of the educative community or teacher to a course.
>- UC.14- (MAN.FR.15 and SER.FR.15)- Generate reports of organizational activity.
>- UC.15- (MAN.FR.16 and SER.FR.16)- Generate reports on the attendance activity.
>- UC.16- (MAN.FR.17 and SER.FR.17)- Generate reports on the results of quality.

## Simply Prioritize

In order to tackle critical functions first, a risk analysis has been made and decremental priorities have been assigned to the Use Cases. The ones with a Higher Priority (That is, a low priority number) will be developed first. That said, here are the Priorities:

>- Priority 1: UC.1
>- Priority 2: UC.2 and UC.13
>- Priority 3: UC.8
>- Priority 4: UC.7
>- Priority 5: UC.3, UC.4, UC.6 and UC.9
>- Priority 6: UC.5, UC.10 and UC.11
>- Priority 7: UC.12, UC.14, UC.15, UC.16

## Use cases diagrams

### Organizer system

![UseCase_Organizer](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/95283299/888ac462-37c6-401a-a06c-e4dc5ed71046)


### Attendee system

![UseCase_Attendee](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/95283299/0f212f6b-a2c4-4ce7-9536-00760aeeee88)

### Manager system

![UC_Managing](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/95283299/48747d00-724d-4d54-8e53-165446044423)

### Server system

![It0-Server](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/95283299/4352bcd3-7318-45a8-af54-84a20fe4f7d0)

## Estimated Efforts

The team has estimated the efforts for each of the Use Cases. The estimated efforts are measured in hours can be seen in the Requirements File, which can be downloaded by clicking [here](https://github.com/ManuehGitHub/ISO2-2023-A02/files/13461799/Requirements.IT0.xlsx).

A summary of the table can be seen here: 
![TABLE](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/95474265/6e9cdc9f-4ad4-4773-965e-3492f6128667)

The total estimated effort for the project is 729 working hours.

## UDP Distribution

We have determined which iterations belong to each cycle of UDP. The inception phase corresponds to Iteration 0 where we defined the life cycle goals and establish the plannification. In the elaboration phase, we determined the system architecture baseline iterations: 1,2,3 and 4 we cover at least one functionality of each system. In the construction phase, we included the iterations that correspond to the initial working capability from 5 to 16. And in transition phase, we included one last iteration for product delivery It17.
 
| INCEPTION | ELABORATION | CONSTRUCTION | TRANSITION |
| --- | --- | --- | --- |
| It0 | It1, It2, It3, It4 | It5, It6, It7, It8, It9, It10, It11, It12, It13, It14, It15, It16 | It17 |



## Project Cost

The estimation of the cost of the project is based on the hours planned for each disciple and the cost per hour:  

>- Requirement Managers: 100 €/hour
>- Analyst: 90 €/hour
>- Designer: 60 €/hour
>- Implementer: 30 €/hour
>- Tester: 20 €/hour

We have additional costs, such as the cost per desk, the cost per building and the fixed costs for the Inception and Transition phases. We have assume that all of these costs will be 2500€ per month and we spend 3 months in total.

![Cost](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/95283299/8efe9c22-72e7-4079-b27e-021c55798ec2)

## Project Calendar
The Project Calendar is the result of putting down the estimated effort for each Use Case on a calendar. The calendar is divided in weeks, and each week has 5 working days. The project starts on the 13st of November and ends on January the 30th.

![calendar](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/95283299/1abf4c70-6546-4e38-aa4e-fe42883a892b)

Here's another calendar with just the beginning and the end of each iteration
![november](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/95474265/d5fbcd97-119e-4c0c-b7e2-d03cf14ba0bd)
![december](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/95474265/60263706-5691-4750-8ee9-fc4d3dd6f341)
![january](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/95474265/3ec25461-3a83-439e-a9f6-6eca93a46b4c)
![february](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/95474265/1007d061-afc1-4d9b-8690-9b8d1950497b)


As a final remark, the file containing the project calendar has been uploaded to the wiki. You can see it [here](https://github.com/ManuehGitHub/ISO2-2023-A02/files/13461804/ISoII_Theoretical_Distribution.xlsx).


## Assumptions made

* One of the assumptions we made is to make the teams multidisciplinary, because the efforts we calculated for each disciplines are not balanced and some teams would work way more than others (which would not be fair as we all have other subjects), and also we want every team to perform in every discipline so it makes the project more interesting.  

* We also mapped 2 functional requirements (FR.13 & FR.14) into one use case (UC.13) because they are very similar and we think it is better to have one use case for both of them.
