# Work with project
In my opinion, working with a project when developing an application should look like playing with LEGO - the final product should be easily assembled from various modules, which can be used in another project.  
To make the work more enjoyable and less painful, I will give you a list of some practices that are useful to follow.  

## Git workflow
Repository maintenance should be transparent, understandable, and organized into specific stages of development.  
Commit names should clearly indicate what was changed or added.
It's common to have several branches when maintaining a repository:
- **Main**: the main branch of the project, which may be empty or correspond to the latest build version, depending on the project. A release environment is set up.
- **Develop**: the primary development branch, where completed tasks are added. A test environment is set up.
- **Production**: a branch for ready-to-release tasks. A release environment is set up.
- **Art**: a separate branch for non-programmer contributors, such as graphic designers.
- **Features**: a collection of branches in which developers create a new branch for each new task. If the project uses a task tracking system, the branch name may include the task number, for example: `features/11-player-movement`.
