## Board
For tracking our SDLC we use [Project board](https://github.com/orgs/epam/projects/14/views/1) in GitHub. We have 6 columns: Backlog, To Do, In progress, Design review, In testing and Ready to release.

<img width="1497" alt="Screenshot 2024-01-22 at 16 33 54" src="https://github.com/epam/UUI/assets/57751283/7c060daa-7625-4c8c-9db6-3d60eaa8d6e4">

**Backlog** column: all the created tasks that have the UUI project appear here. It happens automatically after creating a new task.

**To Do** column: when a task is scheduled for execution, it falls into this column.

**In progress** column: tasks get here after they are taken into work.

**Design review** column: if the task needs to be reviewed by designers, it should turn out in this column after the "In progress" column.

**In testing** column: after the end of the development process, developer creates a PR, the code is merged into the [Dev branch](https://uui-dev.epm-ppa.projects.epam.com/?theme=electric), and the task is moved to this column.
Testing on the project occurs only according to the Black box method, therefore, only those tasks that the tester can check get into this column.
If the tester cannot check the task using the Black box method, developer moves it immediately from the "In process" column to the "Ready to release" column.

**Ready to release** column: when the task is verified, the tester moves it in this column.
The task also gets here bypassing the column "In testing", if the tester cannot check it using the Black box method.

After release, all tasks from the column **Ready to release** are closed with "_Released in ver. X.Y.Z_" comment and archived.

## Acceptance Criteria for Task (bug, feature, improvement)
1. Task should be merged to the [Dev branch](https://uui-dev.epm-ppa.projects.epam.com/?theme=electric) (need GlobalProtect);
2. If the task hasn't been completely implemented or if there are differences from the description → Add a comment directly to the task;
3. If you have fixed a bug or added code that should be tested → Add tests;
4. Check that the test suite has passed (yarn test), update the snapshots if necessary;
5. If you make Api changes or add New Functionality → Add example(s) to the component _Documentation_ and update _Property Explorer_ page;
6. Add a short description of your changes (fix, new functionality, etc.) to the [changelog.md](https://github.com/epam/UUI/blob/main/changelog.md).

More details on developing and creating a PRs can be found [here](https://github.com/epam/UUI/blob/main/CONTRIBUTING.md#creating-a-pull-request).

## Task Types
At the moment we use three main types of issues: bugs, features, and improvements.

### Bugs
A software bug is an error, flaw or fault in the design, development, or operation of computer software that causes it to produce an incorrect or unexpected result, or to behave in unintended ways (from [Wikipedia](https://en.wikipedia.org/wiki/Software_bug)).
We use the label _**bug**_ for this type of issues. Also we can add additional labels, e.g. RTE, Promo, Loveship, etc. More information on how to report a bug you can find here.

![image2022-6-15_23-58-52](https://github.com/epam/UUI/assets/57751283/d472f699-5917-446d-9a36-d95571d3858d)

### Feature
Any new characteristic of our library, e.g. new component, changing an existing component, adding properties, etc.
We use label _**feature**_ for this type of issues. Also we can add additional labels as well as for bugs.

![image2022-6-16_0-7-19](https://github.com/epam/UUI/assets/57751283/65216629-11d4-42ad-8f25-5c2de7c64461)

### Improvement
If a part of a component or functionality can be improved, we use the label _**improvement**_.

![image2022-11-14_23-1-33](https://github.com/epam/UUI/assets/57751283/2234d9fe-4a64-4730-83f6-42258bf0a269)

### Draft
These are tasks that we are use only in the project team.

![image2023-1-26_11-35-34](https://github.com/epam/UUI/assets/57751283/077e2458-c8b7-4954-9b37-11f3b26d6981)

## How to Move Tasks Around the Board
There are two ways to move tasks around the board:

#### Using drag and drop
![image2023-1-26_11-39-3](https://github.com/epam/UUI/assets/57751283/ce22d7b1-5bab-43f8-a057-9dcafd83b2aa)

#### Changing the type of a column inside a task
![2023-01-26_11h39_35](https://github.com/epam/UUI/assets/57751283/71cdd133-1355-4d2c-907f-268b0b503ab4)
