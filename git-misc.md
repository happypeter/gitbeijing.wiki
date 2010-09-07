### how to restore a deleted file
   
   1. Use `git log --diff-filter=D --summary` to get all the commits which have deleted files and the files deleted;
   2. Use `git revert $commit` to revert that particular commit.

### git-clone --depth
