![](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/96320400/0bf210a8-2edf-4b2b-a336-2ea9f43b325a)

## What is this section for?

This section has the goal of informing about the plan, procedures, and the rest of the things about the project related to Configuration Management.

## Index

- [Change Management](#change-management)
- [Version Management](#version-management)
- [Branch Management](#branch-management)
- [Software Construction Management](#software-construction-management)
- [Release Management](#release-management)

## 1. Change Management

Our Process for Change Management has been approved by the team and is as follows:

#### 1.1. Change Proposal Identification

During the process of development, the team has considered different types of change proposals:

* Any change proposal regarding the **development of an iteration**. It is a scheduled change as it follows the project plan.

* Any change proposal made for **bugfixing**. It is an unscheduled change as it is not planned.

#### 1.1.1. Change Management Procedure for scheduled changes

Anytime a schedule change will be made, the following steps must be followed:

 1. Following the schedule, the team assigned will make a comment on the corresponding GitHub Issue, stating that they are working on it. The tags of the issue will be updated to reflect the new state of it as "In development".

 2. The team assigned to it, starts working on the change. When all tasks are done, the team will notify the Configuration Manager by writing a comment in the corresponding GitHub Issue.

 3. The Configuration Manager will review the imminent change and decide whether to approve it or not. If approved, the Configuration Manager will do the corresponding merges and close the issue. The tags of the issue will be updated to reflect the new state of it as "Finished".
 
#### 1.1.2 Change Management Procedure for unscheduled changes

Anytime a change is to be made to the project, the following steps must be followed:

 1. In case it is an unscheduled change, the proposal must be made by the group that detected the bug. It should be brought to the Configuration Manager (leader of the project), who will decide whether to approve it or not, after evaluating the impact that would have on the project.

 2. After a change proposal has been approved, the Configuration Manager will create a GitHub Issue with the tasks to be done to implement the change.

 3. The team assigned to it, starts working on the change. When all tasks are done, the team will notify the Configuration Manager.

 4. The Configuration Manager will review the imminent change and decide whether to approve it or not. If approved, the Configuration Manager will do the corresponding merges and close the issue.

## 2. Version Management

The team will use semantic versioning for the project versioning. In general:
* The version will be **x.y.z**, explain later for each of the cases.
* We will increase by 1 to 1 for each number.
* For the Alpha and Beta releases we will include the version and the type of release as in this example: x.y.z-alpha and x.y.z-beta

The version will be updated in the following cases:

### 2.1 Class Versioning

    **x.y.z**

        x: major changes that break compatibility with interacting classes
        y: minor changes that do not break compatibility with interacting classes
        z: bugfixes/patches

Starting version: v.0.1.0

The **x** is increased when those that make the current state incompatible with the previous classes, the **y** is incremented when we make any change that does not affect compatibility and the **z** is increased when there is a bugfix or we add a patch.

The **x** is increased when we add a new class or classes, the **y** is incremented when we add a new method or methods and the **z** is increased when there is a bugfix or we add a patch.

### 2.2 Module Versioning

    **x.y.z**

        x: major Integration
        y: minor Integration
        z: bugfixes/patches

Starting version: v.0.1.0

The **x** is increased when we add a new package or packages, the **y** is incremented when we add a new class or classes and the **z** is increased when there is a bugfix or we add a patch.

### 2.3 Release Versioning

    **X.Y.Z**

        X: big features
        Y: minor features
        Z: bugfixes/patches

- Starting version: v.0.1.0 (initial development)
- Alpha version: v.1.0.0-alpha
- Beta version: v.1.0.0-beta
- Final version: v.1.0.0 (public API)


The **X** is increased when we finish a cycle, the **Y** is incremented when we finish an iteration and the **Z** is increased when there is a bugfix or we add a patch.   



## 3. Branch Management

The team will use the following branches, taking into account that we have 4 different systems (Organizer, Attendee, Manager and Server). The naming of each system is formed by taking the first three letters of each name. We have a branch for each system, inside of them we include the following branches:[^1](#note)

* **System-Main**: This branch will contain the latest stable version of the system. It will be updated with every approved pull-request from the release branch.

* **System-Development**: This branch contains advancements in the development of the project features.

* **System-Feature-N branches**: These branches will be created for every feature to be implemented. There will be a branch for every iteration, where N it's the number of the iteration. 

* **System-Release branches**: These branches will be created for pre-release bugfixes, in the testing phase. After they are all done, they will be merged into the main branch. We will make another release branch when all the current ones are being used.

* **System-Hotfix branches**: Used for fixing bugs in the main branch. After they are all done, they will be merged into the main branch.

* **Documentation**: This branch exists apart from the other ones. All the documentation of the project (Diagram Images and the final VPP Project Snapshot) Will be contained here

One example of the branching name is the following:

![branches](https://github.com/ManuehGitHub/ISO2-2023-A02/assets/95283299/55d9d1ba-c967-47ef-8227-693144a1b176)

>[!NOTE]
>In [Emergency meeting 1](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Meetings#emergency-meeting-1), we changed our initial approach to the branches, after the feedback received from our boss. Previously we only had one branch for all the systems but the hierarchy is still the same.

## 4. Software Construction Management

The Java version used for the project is the latest one **Java 8** and the Java JDK version will be at least v17.0.4.  

Software development tools: **Visual paradigm v17.0**, for analysis and designing phase and **Eclipse** for implementation and testing, the following tools will be integrated with Eclipse to simplify the development process:

We are using **Git** for version management.

The Tool **Maven** will perform the Software Construction management tasks and dependency assignments.

The package **JUnit** will be used for testing.

The team will make a build of the project once the iteration is finished. Any bug encountered for each build will be fixed and a new build will be made. We will follow this procedure until a stable version of the increment is reached.

## 5. Release Management

The release plan should include main details about software use and the corresponding executable code. 

When we are about to finish a cycle (that is, on the Transition Phase), first we create a new **alpha release** after finishing the construction phase (X.Y.Z-alpha) that will be available only for a small number of stakeholders (testers from the development team) and will last for an entire week. After correcting the alpha release, we would have a new beta release (X.Y.Z-beta) for a bigger number of stakeholders to give feedback for another week . After correcting the **beta release**, we would have a new final release (X.Y.Z) open to the public. Then, the **final release** (X.Y.Z) is the public API available for everyone. In the case of the first cycle, this version would be available on 22/12/2023.

* Alpha release: it begins on 11/12/2023 and lasts on 14/12/2023
* Beta release: it begins on 15/12/2023 and ends on 21/12/2023
* Final release: on 22/12/2023

>[!NOTE]
>In [Release page](https://github.com/ManuehGitHub/ISO2-2023-A02/wiki/Releases) There's the final configuration of each release and the changes made on their scheduling.
