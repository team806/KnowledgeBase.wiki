# What are these?
* Git is a version control system, a software tool that allows us to take snapshots (“commits”) over time of how the code looks. This allows us to understand why and when changes were made, undo errors, and combine work from multiple people into a single product. It is distributed as a command-line tool (run from a terminal with text commands) but some tools such as VSCode can provide a graphic interface for common features.
* GitHub is an online hosting and collaboration tool that allows users to host Git projects, provides workflows for collaborating on code changes, storing documentation, tracking code issues, and more.
* Codespaces is a GitHub feature that allows users to develop code in a project in a VSCode-like environment entirely within a web browser—if you can log into GitHub, you can write and test code without needing to install any special software at all!

# Git repositories
Git *repositories* (“repos”) is a collection of files and directories (folders) of your software project, along with all of the history of those files (Git hides this away from you but still allows you to interact with it when you use the Git tool). Git is distributed—there can be multiple copies that each have history of the project, and users can move changes between these repositories to share and release code. In our usage, GitHub will hold a main copy of the repository on the team806 organization page and one for each user’s [*fork*](#forks). If using a computer (such as the driver station), that computer will also have a copy.

# Branches
*Branches* allow you to split the history at a certain commit and work on parallel timelines (and they can be joined together again in the future). Git tracks history of commits with a special fingerprint of the repository contents, so Git will recognize the same commits across different repositories, but different copies will have their own branches. In our usage, one user might have a branch on both their computer’s repository and on their GitHub fork, another user might only have a different branch on GitHub and be using Codespaces, and the main repository will likely not have either branch.

# <a name=“forks”></a>Forks
Forks allow different users to contribute changes to code and suggest them back to the main code repository. Users will create branches in their forks, make code changes, and open a *Pull Request* (“PR)” to merge those changes back into the main branch of the main repository. The pull request will include a description the coder writes up, and other users can comment on the pull request or any of the changed lines in the code changes.

# Working on a code change with the above tools
1. Go to your fork of the robot code project
2. Click the button for branches (above and to the left of the list of files and directories)
3. Click “New Branch” and enter a name, then click “Create new branch”
4. Click the “Code” tab in the page to return home.
5. In the branch drop-down (it should be on main to start with), choose your new branch
6. Click the green “Code” button and choose the “Codespaces” tab.
7. Click the + at the top to make a Codespace for your new branch.

# External resources
* [Pro Git book](https://git-scm.com/book/en/v2)
* [GitHub docs](https://docs.github.com/en)