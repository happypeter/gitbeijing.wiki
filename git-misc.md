### how to restore a deleted file
   
   1. Use `git log --diff-filter=D --summary` to get all the commits which have deleted files and the files deleted;
   2. Use `git revert $commit` to revert that particular commit.

### git-clone --depth

### give all file names in a repo
    
    git log --all --pretty=format:  --name-only | sort -u

### git mergetool

_meld_ looks better than _vimdiff_


### create a real tag

Use this command to create the real tag object without signing it

    tag -a v0.1 HEAD

you also need this

    git push --tags

to really push the tag to the remote

