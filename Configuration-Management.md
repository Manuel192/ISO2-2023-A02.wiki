## What is this section for?

This section has the goal of informing about the plan, procedures and the rest of the things about the project related to Configuration Management.

## Index


## Change Management

Our Process for Change Management has been approved by the team and is as follows:

1. Change Proposal Identification

During the process of development, the team has considered as possible change proposals the following:

* Any change proposal regarding the development of an iteration. It is a scheduled change as it follows the project plan.

* Any change proposal made for bugfixing. It is an unscheduled change as it is not planned.

2. Change Management Procedure

Anytime a change is to be made to the project, the following steps must be followed:

    1. In case it is an unscheduled change, the proposal must be made by the person who detected the bug. It should be brought to the Project Leader, who will decide whether to approve it or not.

    2. After a change proposal has been approved, the Project Leader will create a GitHub Issue with the tasks to be done to implement the change.

    3. The team starts working on the change. When all tasks are done, the team will notify the Project Leader.

    4. The Project Leader will review the inminent change and decide whether to approve it or not. If approved, the Project Leader will do the corresponding merges and close the issue.

3. Version Management

The team will use semantic versioning for the project versioning. The version will be updated in the following cases:

* Release Versioning

    **x.y.z**

        x: big features
        y: minor features
        z: bugfixes/patches

* Module Versioning

    **x.y.z**

        x: major Integration
        y: minor Integration
        z: bugfixes/patches

* Package Versioning

    **x.y.z**

        x: major Integration
        y: minor Integration
        z: bugfixes/patches

* Class Versioning

    **x.y.z**

        x: major changes that break compatibility with interacting classes
        y: minor changes that do not break compatibility with interacting classes
        z: bugfixes/patches

4. Branch Management

The team will use the following branches:

* Main: This branch will contain the latest stable version of the project. It will be updated with every release.
* Develop: This branch contains advancements in the developments of the project features.
* Feature branches: These branches will be created for every feature to be implemented. There will be a branch for every iteration
* release branches: These branches will be created for pre-release bugfixes. After they are all done, they will be merged into the main branch.
* hotfix branches: Used for fixing bugs in the main branch. After they are all done, they will be merged into the main branch.

5. Software Construction Management

The Software Construction management tasks and dependency assignments will be performed by the Tool **Maven**.

The team will make a build of the project once the iteration is finished. Any bug encountered for each build will be fixed and a new build will be made. We will follow this procedure until a stable version of the increment is reached.

6. Release Management

A release plan will be made at the end of each iteration implementation phase. This release plan should include main details about software use and the corresponding executable code. After delivering the slice of the product, the customers can try it out to give feedback to the team, that is, stating the version as a Beta version.

