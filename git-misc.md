### how to restore a deleted file
   
   1. Use `git log --diff-filter=D --summary` to get all the commits which have deleted files and the files deleted;
   2. Use `git revert $commit` to revert that particular commit.

### git-clone --depth

### give all file names in a repo
    
    git log --all --pretty=format:  --name-only | sort -u

    
### git-rebase

    git rebase -i HEAD^^
    
### [linus rebase comment](http://article.gmane.org/gmane.comp.version-control.bazaar-ng.general/18353)
    
    For example, the whole "rebase" thing (or explicitly making cherry-picking 
    easy) is something that a number of kernel people do, and even if I have 
    to admit to not liking the practice very much (it kind of hides the "true" 
    development history), it does have huge advantages, and it makes history a 
    lot easier to read.

### rebase with a remote branch

git rebase git@github.com:happypeter/GitBeijing.wiki.git master
