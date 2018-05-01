1. Development starts with an assigned issue in [zenhub](https://www.zenhub.com/)
1. Cut a feature branch of develop for the issue:

    ```
    $ git checkout develop
    $ git pull
    $ git checkout -b <issue num>_<description>   # e.g. 123_reset_password_email
    ```    

1. Create a remote tracking branch, allowing others to see/comment on the feature branch

    ```
    $ git push origin <issue num>_<description>
    ```

1. Proceed with development locally, commit and push often until you are done and ready for code review. 

1. Make a pull request on Github using the following template:

> (#123) Issue summary
>
> Description of changes 
> More description of changes 
> More description of changes 

1. Complete all verification steps including code review.

1. Rebase interactively master into your feature branch in order to clean by squashing the commits

    ```    
    $ git fetch origin develop:develop
    $ git checkout <issue num>_<description>
    $ git rebase develop
    $ git rebase -i HEAD~3 # in order to squash the last 3 commits (might be more or less than 3)
    $ git push origin <issue num>_<description> --force # be careful there because if you screw up locally you just broke your remote branch 
    ```    

1. Merge the feature branch into master
    
    ```
    $ git checkout develop
    $ git pull
    $ git merge --no-ff --no-commit <issue_num>_<description>
    $ git commit # using the commit message template 
    $ git push origin develop
    ```    

1. Remove the feature branch
 
    ```  
    $ git checkout develop
    $ git branch -d <issue_num>_<description> # remove the feature branch locally
    $ git push origin :<issue_num>_description> # remove the remote branch
    ```