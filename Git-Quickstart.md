  
## Basics   
  
### getting a repo :  
    mkdir easysoa-myrepo  
    cd easysoa-myrepo  
    git init  
    git remote add origin git@github.com:easysoa/easysoa-myrepo.git 
  
(if it doesn't exist yet, first create asysoa-myrepo in github in the [easysoa organization](http://github.com/easysoa))

### update and commit :  
    git fetch origin  
    git merge origin/master  
    # check whether there is any merge work left to do :  
    git status  
    # commit all (for finer control, use add / remove) and enter a commit message :  
    git commit -a  
    git push origin  
  
  
## More   
  
### forking someone else's repo  
(only do that if you don't have the rights on said repo)

First [fork it as your own on github](http://help.github.com/fork-a-repo/), then get your forked one, and finally add the upstream remote :  

    git remote add upstream git@github.com:someoneelse/hisrepo.git  

When updating, first fetch and merge from the upstream remote :  

    git fetch upstream
    git merge upstream/master  

to ask for contributing your commits to the upstream, do a [Pull Request](http://help.github.com/send-pull-requests/) on them.
  
### simpler updates
    git pull
    git push

Pulling is the same as doing a fetch & merge. For this to work, your preferred branch must be known, either by creating the repo using clone instead of git & remote add

    git clone git@github.com:easysoa/easysoa-myrepo.git 

or by adding in your .git/config

    [branch "master"]
        remote = origin
        merge = refs/heads/master


### solving merge conflicts
A conflict happens when the same file has seen different commits in parallel on its local and remote repository. It can be solved as shown above by doing a merge and committing it. However, there are often better alternatives, especially when it gets complex :

* if you've not yet committed, put uncommitted work temporarily aside, and "pop" it back once (auto)merge is done : [stash](http://dlinsin.blogspot.com/2009/07/git-stash.html)
* if you've committed but not yet pushed, delete your last commit(s): [reset](http://nakkaya.com/2009/09/24/git-delete-last-commit/)
* if you've already pushed, add another commit that reverts changes back : [revert](http://nakkaya.com/2009/09/24/git-delete-last-commit/)


## Repo refactoring

### moving a repo
from your account to the easysoa organization : clone --bare, then push --mirror (see http://help.github.com/moving-a-repo/ )

existing clones can be pointed to the new repo using :  

    git remote set-url <name> <url>  

### merging differents repo with history

Go in the project where you want to merge another project. Then execute the following commands (`<projectName>` is the name of the project to merge):

    git remote add -f <projectName> <projectUrl>
    git merge -s ours <projectName>/master
    git read-tree --prefix=<projectName>/ -u <projectName>/master
    git commit
    git push origin


## Best practices
*DISCLAIMER* these are not official git best practices by any means, only what I use and deem useful in the EasySOA project.


## FAQ  
   * when working less often than others, keep the commit history simple and without big merges for small commits, using one of the merge alternatives described above, or [rebase](http://gitready.com/intermediate/2009/01/31/intro-to-rebase.html) to create one big plain commit instead of merging your branch
   * how to mirror a repo : git clone --mirror git@github.com:easysoa/EasySOA.git
 and how to keep it up to date : git fetch -q --all (thanks [redmine](http://www.redmine.org/projects/redmine/wiki/HowTo_keep_in_sync_your_git_repository_for_redmine)
   * git can't work because of an index-lock file in .git/ : with EGit doesn't work, with shell just remove it  
