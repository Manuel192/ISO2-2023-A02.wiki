
![](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/96320400/0d0c5400-7f6e-42d4-a987-d80cb73707cd)

# Purpose

240-minute meeting, held on 23rd November, whose point is to discuss some issues realized by our boss' feedback and their impact on the project plan and organization. As well, we will need to progress on finishing the Inception phase once and for all.

# Attendance list

>- Elena Ballesteros Morallón
>- Helena Neves García
>- Lucía Martín Serrano
>- Manuel Perales Briones
>- Miguel Ángel Ruiz Arreaza

# Issues found and solutions

## 1. Fix Functional Grouping

The team realized that functional grouping aimed to simplify calculi on effort weights. Still, the team also applied it to group requirements of different systems into a common functional requirement, which is not correct since functional requirements must be distinguished by the system.

Our solution is to change the names of the requirements by adding a prefix (ORG for Organizer, ATT for Attendee, MAN for Manager and SERV for Server), and then grouping it by Use Cases.

## 2. Traceability in Iterations

Our current organization does not provide real traceability of the contributions made to each system, the only name of the iteration does not provide enough information about the systems which are going to see an increment.
Previous plannification representation:
![Wrong_plannification](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/95474265/f93c2645-b8a1-44fd-87ca-b75fa0d42c5e)

The solution proposed includes changes to the plannification representation: The names of the affected systems will be written alongside the iteration number. Moreover, we have added a distinct red border indicating on which days an iteration would be finished and another calendar was made to show this.

## 3. Branching readjustment

The branching system proposed in our initial configuration management plan was found inadequate for the scope of our project since a single main branch corresponds to a single system (Our architecture counts 4 systems). The most sensible decision is to define a new branching system so that the ongoing iterations will be affected as little as possible.

The new branching management defines 4 main branches (one for each system), each one with a self-instance of the previously defined 4 branches. Here is one example:

`ORG-main --> ORG-feature, ORG-development, ORG-release, ORG-hotfix`

Additionally, a new specific branch for the Documentation of the project will be created: the documentation branch where we will store the visual paradigm files. 

## 4. Maven project structure

Following the previous issue, the Maven project structure will be modified to adapt to the new branching system. We would need to delete the actual content of the main branch to create the new structure (so that the new branches won't have files that are not correctly placed). A new Maven project will be created for each system, reusing the original template.

## 5. Use Case Diagram fix

The Use Case Diagrams were wrongly designed since they did not represent the correct relationships between the Use Cases and the systems. We tried to represent an architecture rather than a set of use cases and their relationships with the systems and the actors.
