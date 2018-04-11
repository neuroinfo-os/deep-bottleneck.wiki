This workflow describes the process of adding code to the repository.

1. Describe what you want to achieve in an issue.
1. Pull the master to get up to date.
    1. `git checkout master`
    1. `git pull`    
1. Create a new local branch with `git checkout -b <name-for-your-branch>`. It can make sense to prefix your branch with a description like `feature` or `fix`.
1. Solve the issue, most probably in several commits.
1. Push your branch to github with `git push`.
1. Go to github and switch to your branch.
1. 