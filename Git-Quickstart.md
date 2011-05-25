  
## Basics   
  
### creating a new repo :  
Create easysoa-myrepo in github in the easysoa organization, then  

    mkdir easysoa-myrepo  
    cd easysoa-myrepo  
    git init  
    git remote add origin git@github.com:easysoa/easysoa-myrepo.git  
  
### update and commit :  
    git fetch origin  
    git merge origin/master  
    # check whether there is any merge work left to do :  
    git status .  
    # commit all (for finer control, use add / remove) and enter a commit message :  
    git commit -a  
    git push origin  
  
  
## More  
  
### getting your existing repo :  
clone it by  

    git clone git@github.com:easysoa/easysoa-myrepo.git  
  
### forking someone else's repo  
at the beginning, fork it as your own on github (see http://help.github.com/fork-a-repo/  )

then clone yours and add the upstream remote :  

    git clone git@github.com:easysoa/easysoa-myrepo.git  
    git remote add upstream git@github.com:someoneelse/easysoa-myrepo.git  

when updating, first fetch and merge from the upstream remote :  

    git fetch upstream
    git merge upstream/master  

to ask for contributing your commits to the upstream, do a Pull Request on them  

### moving a repo
from your account to the easysoa organization : clone --bare, then push --mirror (see http://help.github.com/moving-a-repo/ )

existing clones can be pointed to the new repo using :  

    git remote set-url <name> <url>  
  
  
## FAQ  
   * when working less often than others, avoiding big merges for small commits : rebase http://book.git-scm.com/4_rebasing.html  
   * git can't work because of an index-lock file in .git/ : with EGit doesn't work, with shell just remove it  
