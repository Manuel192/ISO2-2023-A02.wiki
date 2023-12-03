# Purpose
110-minute meeting, held at 16.00 PM on Saturday, December the 2nd, with the purpose of discussing some emerging issues concerning the current architecture decision.

# Attendance list

>- Elena Ballesteros Morallón 
>- Lucía Martín Serrano
>- Manuel Perales Briones
>- Miguel Ángel Ruiz Arreaza
>- Aymina Yilik

The member **Helena Neves García** did not attend the meeting due to being busy with work. The member **Dilan Kubay** did not attend the meeting for unknown reasons.

# Issues

## 1. Use Case Diagram Overcomplexity

Some team members complained the diagram being too much complex for them to handle, which provokes an overload in the effort to understand the important aspects of the project.

For that reason, we decided to erase every complex mechanism added to these diagrams (This involves inclusions and derivations being removed). These changes will be available on the VPP snapshot added at the end of the project.

## 2. Need for a Login

Many interactions and design decisions involve the use of a class Member or User. The doubt of the system's security regarding authentication arised on the meeting discussion, And we ended up reaching the conclusion of the project needing an authentication service.

Luckily, we have faced these kind of problems beforehand, and we will reuse the classes concerning the login service from an External Project. The use of this module can be seen from Iteration 4 onwards. This change will be notified on [Iteration 0](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-0%E2%80%90We-need-a-Project-Plan).

## 3. Utility Module addition

For various meetings, the team suggested the idea of gathering some use cases on an utility module, which would be used in every client. After thorough discussion, we realized that our architecture conception was wrong right from the start, and that this necessary change would lead to a drastic change of the plan and the things developed in the project so far.

In order to minimize the changes made to the plan, we decided that the efforts for each use case contained in such module would be the total from the hours spent in the rest of the systems (using functional grouping), and then completely erasing the requirements that were duplicated in the clients (but not on the server, since there are major changes from the ones on the clients), along with their efforts. This new utility module will be stored in a branch called "Utilities". This will also mean a change in the plan proposed on [Iteration 0](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Iteration-0%E2%80%90We-need-a-Project-Plan) and the branching distribution proposed on [Configuration Management](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Configuration-Management).

# Tasks for the next Meeting

For the next meeting, we have these plans:

* Incorporate the changes described in the [Issues](#issues) section.

* Keep following the plan as expected until all the changes take place in order to avoid delay as much as possible.
