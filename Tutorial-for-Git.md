## What is Git?
Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.  Git is used to tracking changes in the source code, enabling multiple developers to work together on non-linear development. Linus Torvalds created Git in 2005 for the development of the Linux kernel.

## Differences between Git and GitHub
| Git | GitHub |
| --- | --- |
| Git is a software | GitHub is a service |
| Git is a command-line tool | GitHub is a graphical user interface |
| Git is installed locally on the system | GitHub is hosted on the web |
| Git is maintained by linux | GitHub is maintained by Microsoft |
| Git is focused on version control and code sharing | GitHub is focused on centralized source code hosting |
| Git is a version control system to manage source code history | GitHub is a hosting service for Git repositories |
| Git has no user management feature | GitHub has a built-in user management feature |
| Git is open-source licensed | GitHub includes a free-tier and pay-for-use tier |
| Git has minimal external tool configuration | GitHub has an active marketplace for tool integration |

## Commonly used Git terms
* `Branch`: A branch is a version of the repository that diverges from the main working project. It is an essential feature available in most modern version control systems. A Git project can have more than one branch. We can perform many operations on Git branch-like rename, list, delete, etc.
* `Clone`: The git clone is a Git command-line utility. It is used to make a copy of the target repository or clone it. If I want a local copy of my repository from GitHub, this tool allows creating a local copy of that repository on your local directory from the repository URL.
* `Master`: Master is a naming convention for Git branch. It's a default branch of Git. After cloning a project from a remote server, the resulting local repository contains only a single local branch. This branch is called a "master" branch. It means that "master" is a repository's "default" branch.
* `Repository`: In Git, Repository is like a data structure used by VCS to store metadata for a set of files and directories. It contains the collection of the file as well as the history of changes made to those files. Repositories in Git is considered as your project folder. A repository has all the project-related data. Distinct projects have distinct repositories.
* `Push`: The push term refers to upload local repository content to a remote repository. Pushing is an act of transfer commits from your local repository to a remote repository. Pushing is capable of overwriting changes; caution should be taken when pushing.
* `Pull`: Pull requests are a process for a developer to notify team members that they have completed a feature. Once their feature branch is ready, the developer files a pull request via their remote server account. Pull request announces all the team members that they need to review the code and merge it into the master branch.

## Some Git commands
* `git init [repository name]`: This command is used to start a new repository.
* `git clone [url]`: This command is used to obtain a repository from an existing URL.
* `git add [file]`: This command adds a file to the staging area.
* `git add *`: This command adds one or more to the staging area.
* `git commit -m “[commit message]”`: This command records or snapshots the file permanently in the version history.
* `git commit -a`: This command commits any files you’ve added with the git add command and also commits any files you’ve changed since then.
* `git status`: This command lists all the files that have to be committed.
* `git rm [file]`: This command deletes the file from your working directory and stages the deletion.
* `git log`: This command is used to list the version history for the current branch.
* `git show [commit]`: This command shows the metadata and content changes of the specified commit.
* `git pull [Repository Link]`: This command fetches and merges changes on the remote server to your working directory.
* `git push [variable name] master`: This command sends the committed changes of master branch to your remote repository.
* `git push [variable name] [branch]`: This command sends the branch commits to your remote repository.
* `git push –all [variable name]`: This command pushes all branches to your remote repository.
* `git push [variable name] :[branch name]`: This command deletes a branch on your remote repository.
* `git tag [commitID]`: This command is used to give tags to the specified commit.
* `git checkout [branch name]`: This command is used to switch from one branch to another.

## References
* https://git-scm.com/
* https://www.simplilearn.com/tutorials/git-tutorial/what-is-git
* https://www.geeksforgeeks.org/difference-between-git-and-github/
* https://www.javatpoint.com/git-terminology
* https://dzone.com/articles/top-20-git-commands-with-examples
