## What is this section for?

This page is about iteration 1, which will consist of developing ORG.FR.01 and SERV.FR.01, which are contained in the UC1 (Add, delete, edit, display and plan an event). This FR1 is part of the organizer and server modules.

## Index

* [ Requirements ](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-1%E2%80%90CRUD-operations#requirements)
* [ Analysis ](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-1%E2%80%90CRUD-operations#analysis)
* [ Design ](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-1%E2%80%90CRUD-operations#design)
* [ Implementation ](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-1%E2%80%90CRUD-operations#implementation)
* [ Testing ](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-1%E2%80%90CRUD-operations#testing)


## Requirements

Done by Elena and Lucia. ![Static Badge](https://img.shields.io/badge/Group%20A-Requirements-blue)

This first iteration corresponds to the FR1 and UC1, about managing events.  
"The organizer would be able to **add**, **edit**, **delete**, and **display** information about their event schedules (classes, labs, tutorials, personalized student attendance, personalized teaching attendance, and exams) and **plan** them.

This means that we need to implement CRUD operations where the user will be able to create and edit the information about the events, and also delete them. There are different types of events but all will be treated in the same way, what will identify them is the title and the date and hours so we can plan them.

To store them we need persistence, so we need a database on the server side.

## Analysis

Done by Elena and Lucia. ![Static Badge](https://img.shields.io/badge/Group%20A-Analysis-green)

![Add, delete, edit, plan   display events - Analysis model](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/127752570/4534471a-b12f-49f2-8b56-ca50bb18c944)

## Design

Done by Miguel Ángel, Manuel and Dilan. ![Static Badge](https://img.shields.io/badge/Group%20B-Design-yellow)

The design involves a Class Diagram regarding the different Models and views of the system, as well as a Control class to interact with each other:

![Add, delete, edit, plan   display events - Design model](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/127752570/fa8b13e8-8b1c-403a-ad06-08c464d53a0e)

**Take a look at the [changes](#note) made**

## Implementation
Done by Miguel Ángel, Manuel and Dilan. ![Static Badge](https://img.shields.io/badge/Group%20B-Implementation-red)

| Class | Version |
| ----- | ------- |
| Event | 0.1.0 |
| UI_DisplayEvents | 0.1.0 |
| UI_CrudEvent | 0.1.0 |
| Control_Events | 0.1.0 |
| Event_Types | 0.1.0 |
| Event_Client_DAO | 0.1.0 |
| Event_Client_Communicator | 0.1.0 |
| Server_Event_Communicator | 0.1.0 |
| Event_Server_DAO | 0.1.0 |
| Broker | 0.1.0 |

Helped by the use of code Autogeneration, we forward-engineered the diagrams from Visual Paradigm to the Eclipse project. Then, we completed the remaining functionality by ourselves.

## Testing

Done by Helena and Aymina.  ![Static Badge](https://img.shields.io/badge/Group%20C-Testing-purple)

Not made

## Changes made

>[!NOTE]
>In [Emergency Meeting 2](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Meeting-Emergency-2) We changed our initial approach for the diagrams, as now we have realized we need to have separate diagrams for the client and server systems.




New diagrams version:
![Add, delete, edit, plan   display events - Client Design model](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/127752570/ce5eef7b-2a8d-4feb-85a1-372344aa4b1e)
![Add, delete, edit, plan   display events - Server Design model](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/127752570/64b10cf0-9fa1-4816-9c51-0955fc36732c)