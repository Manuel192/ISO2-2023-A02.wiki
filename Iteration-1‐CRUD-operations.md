## What is this section for?

This page is about iteration 1, which will consist of developing ORG.FR.01 and SERV.FR.01, which are contained in the UC1 (Add, delete, edit, display and plan an event). This FR1 is part of the organizer and server modules.

## Index

* [ Requirements ](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-1%E2%80%90CRUD-operations#requirements)
* [ Analysis ](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-1%E2%80%90CRUD-operations#analysis)
* [ Design ](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-1%E2%80%90CRUD-operations#design)
* [ Implementation ](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-1%E2%80%90CRUD-operations#implementation)
* [ Testing ](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-1%E2%80%90CRUD-operations#testing)


## Requirements

Done by Elena and Lucia.

This first iteration corresponds to the FR1 and UC1, about managing events.  
"The organizer would be able to **add**, **edit**, **delete**, and **display** information about their event schedules (classes, labs, tutorials, personalized student attendance, personalized teaching attendance, and exams) and **plan** them.

This means that we need to implement CRUD operations where the user will be able to create and edit the information about the events, and also delete them. There are different types of events but all will be treated in the same way, what will identify them is the title and the date and hours so we can plan them.

To store them we need persistence, so we need a database on the server side.

## Analysis

Done by Elena and Lucia.

![It1-Analysis](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/95474265/80e36917-8a4d-438e-a472-6811ecb431b8)

## Design

Done by Miguel Ángel, Manuel and Dilan.

CLASSES FOR ORGANIZER & SERVER:
* Event (v.1.0.0)

CLASSES FOR THE ORGANIZER:
* UI_DisplayEvents (v.1.0.0)
* UI_CrudEvent (v.1.0.0)
* Control_Events (v.1.0.0)
* Event_Types (v.1.0.0)
* Event_Client_DAO (v.1.0.0)
* Event_Client_Communicator (v.1.0.0)

CLASSES FOR THE SERVER:
* Server_Event_Communicator (v.1.0.0)
* Event_Server_DAO (v.1.0.0)
* Broker (v.1.0.0)

The design involves a Class Diagram regarding the different Models and views of the system, as well as a Control class to interact with each other:

![Design Class Diagram](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/96320400/ba0a4793-be64-4598-90b6-4b6731750d6a)

## Implementation
Done by Miguel Ángel, Manuel and Dilan.

Helped by the use of code Autogeneration, we forward-engineered the diagrams from Visual Paradigm to the Eclipse project. Then, we completed the remaining functionality by ourselves.

## Testing

Done by Helena and Aymina.  

Not made