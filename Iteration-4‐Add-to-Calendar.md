# What is this section for?

This page is about Iteration 4, which develops ATT.FR.07 and SERV.FR.07, all contained in UC7 (Add an Event to the Calendar).

# Index

* [Requirements](#requirements)
* [Analysis](#analysis)
* [Design](#implementation)
* [Implementation](#implementation)
* [Testing](#testing)

# Requirements

Made by Miguel Ángel and Manuel. ![Static Badge](https://img.shields.io/badge/Group%20B-Requirements-blue)

There are four systems in which this requirement must be satisfied: the Organizer System, the Attendee System, the Manager System and the Server System. The requirement states that the users of the previously mentioned systems will be capable of adding an existing event to the Event Calendar. In case that a fail occurs, an error message will show and the operation will be cancelled. To carry out this use case, we will need to:

* Implement a calendar UI system.
* Make a new database entry for calendars.
* Modularize with a Calendar data structure.

# Analysis

Made by Miguel Ángel and Manuel. ![Static Badge](https://img.shields.io/badge/Group%20B-Analysis-green)

![](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/127752570/f0b1744d-cb51-452e-8bdf-c816ea51d7e8)

# Design

Done by Lucía and Elena. ![Static Badge](https://img.shields.io/badge/Group%20A-Design-yellow)

The classes are the same in the three client systems as it can be seen below, they should be implemented as a module that will be reused.

Old version:
![It4-Design Class Diagram-Attendee](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/95283299/efaa5edd-b0de-4321-9cf9-9f8cda77a02f)

**Take a look at the [changes](#note) made**

# Implementation

Done by Lucía and Elena. ![Static Badge](https://img.shields.io/badge/Group%20A-Implementation-red)

| Class | Version |
| ----- | ------- |
| UI_AddToCalendar | 0.1.0 |
| Control_Calendar | 0.1.0 |
| User | 0.1.0 |
| Event | 0.1.0 |
| Alarm | 0.1.0 |
| Client_communicator | 0.1.0 |
| Server_communicator | 0.1.0 |
| Calendar_DAO | 0.1.0 |
| Broker | 0.2.0 |

# Testing

Done by Helena. ![Static Badge](https://img.shields.io/badge/Group%20C-Testing-purple)

Not done.

## Changes made

>[!NOTE]
>In [Emergency Meeting 2](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Meeting-Emergency-2) We changed our initial approach for the diagrams, as now we have realized we need to have separate diagrams for the client and server systems.

New version:
![Add to calendar - Client Design Model](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/127752570/e9e5316f-6d1b-4131-9aab-9ecd8899c0c0)
![Add to calendar - Server Design Model](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/127752570/04f927cb-9a27-4065-a3fe-48fc36960048)
