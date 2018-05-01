# Development Workflow
====================


1. Development starts with an assigned issue.
1. Cut a feature branch of master for the issue:

    ```
    $ git checkout master
    $ git pull
    $ git checkout -b <issue num>_<description>   # e.g. TST-123_reset_password_email
    ```    

1. Create a remote tracking branch, allowing others to see/comment on the feature branch

    ```
    $ git push origin <issue num>_<description>
    ```

1. Proceed with development locally, commit and push often until you are done and ready for code review. 

1. Make a pull request on Github using the following template:

> Issue TST-123: Issue summary
>
> https://github.com/my_company/my_project/issues/123
>    
> Description of changes 
> More description of changes 
> More description of changes 

1. Complete all verification steps including code review.

1. Rebase interactively master into your feature branch in order to clean by squashing the commits

    ```    
    $ git fetch origin master:master
    $ git checkout <issue num>_<description>
    $ git rebase master
    $ git rebase -i HEAD~3 # in order to squash the last 3 commits (might be more or less than 3)
    ```    

1. Merge the feature branch into master
    
    ```
    $ git checkout master
    $ git pull
    $ git merge --no-ff --no-commit <issue_num>_<description>
    $ git commit # using the commit message template 
    $ git push origin master
    ```    

1.  Close the pull request in Github.

1. Remove the feature branch
 
    ```  
    $ git checkout master
    $ git branch -D <issue_num>_<description> # remove the feature branch locally
    $ git push origin :<issue_num>_description> # remove the remote branch
    ```