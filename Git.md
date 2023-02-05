# Motivation 
Git is a version control system that allows developers to track and manage changes to their codebase over time. Using Git can be beneficial for several reasons:
1. Collaboration: Git makes it easier for multiple developers to work on the same codebase simultaneously by providing a central repository where code changes can be tracked and merged.
1. History: Git keeps a complete history of all codebase changes, making it easy to roll back to previous versions or see who made specific changes.
1. Branching: Git allows developers to create separate branches of the codebase, which can experiment with new features or fix bugs without affecting the main codebase.
1. Reuse: Git makes it easy to share code with other developers or to reuse code from other projects by using features such as branching and merging.
Overall, using Git can help developers to work more efficiently, to track and manage code changes more effectively, and to collaborate more effectively with other developers.

# git vs github
Git and GitHub are two related but distinct tools often used in software development.

Git is a version control system that allows developers to track and manage changes to their codebase over time. Git allows developers to create a local repository on their own machine where they can track and manage code changes, and it also provides tools for merging and sharing code with other developers.

GitHub is a web-based platform that provides hosting for Git repositories and tools for collaborating on and managing code projects. GitHub provides a central repository where developers can store and share their code, as well as tools for tracking issues, reviewing code changes, and managing project workflows.

In summary, Git is a version control system that is used to manage code changes locally, while GitHub is a platform that provides hosting and collaboration tools for Git repositories. Developers often use both Git and GitHub together to manage and collaborate on code projects.


## github features:
### issues
In GitHub, issues are a way to track and manage tasks, bugs, and other issues related to a code project. Issues can be created and assigned to team members, and they can be used to track the progress of work and to communicate with other team members.
To use issues in GitHub, you can follow these steps:
1. Go to the Issues tab of your repository on GitHub.
1. Click the "New issue" button to create a new issue.
1. Enter a descriptive title and a detailed description of the issue. You can also assign the issue to a specific team member or label it with a specific tag.
1. Click the "Submit new issue" button to create the issue.
Once an issue has been created, it can be assigned to a team member, commented on, and labeled with tags to help organize and track the work. Issues can also be closed when they are completed or resolved.

### Milestones
Milestones are a way to track and manage work progress on a code project. Milestones can be used to group and track related issues, and they can be used to set deadlines and measure the progress of work over time.
Once a milestone has been created, you can add issues to it by clicking the "Add issues to this milestone" button and selecting the relevant issues. You can also track the milestone's progress by viewing the number of open and closed issues within the milestone.

### Pull requests
a pull request is a way for a developer to propose and collaborate on changes to a codebase. Pull requests can be used to propose code changes, to review code changes made by other developers, and to merge code changes into the main branch of a repository.

To use pull requests in GitHub, you can follow these steps:
1. Create a new branch in your repository for your proposed code changes.
1. Make the code changes on the new branch and commit them to the branch.
1. Go to the Pull requests tab of your repository on GitHub.
1. Click the "New pull request" button to create a new pull request.
1. Select the branch with your code changes as the "compare" branch and the repository's main branch as the "base" branch.
1. Review the changes in the pull request and add a descriptive title and detailed description.
1. Click the "Create pull request" button to create the pull request.
Once a pull request has been created, other developers can review the changes and discuss them with the proposer. If the changes are approved, they can be merged into the repository's main branch.

### Discussions
\<TODO\>


# Simple guide- Minimal flow to add to the project 
## (1) Clone from repository  
- ```git clone https://github.com/amichai-bd/riscv_manycore_mesh_fpga.git  ```    
- ```cd riscv_manycore_mesh_fpga  ```  

## (2) Create a new branch  
```git checkout -b "branch_name"```  
  
## (3) Modified, staging and commits  
- make your changes  
- ```git add .```   
- ```git commit -m 'your commit'  ```   
  
## (4) Pull from origin/master (to make sure no conflicts)  
- ```git pull origin master ```  
- solve conflicts if needed
  
## (5) Push to origin
- ```git push origin "branch_name"```  

## (6) Add a pull request
- From "https://github.com/" add a pull request by "Pull requests->New pull request"


# Advanced flows

### merge conflict

### amend commits

### revert commit

