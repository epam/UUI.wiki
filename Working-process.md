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