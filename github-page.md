# How to create _github pages_(for a project)

##  Create a empty branch named gh-pages 

    git symbolic-ref HEAD refs/heads/gh-pages
    git rm --cached -r .
    rm -rf * 
    rm .gitignore
    git commit --allow-empty -m "init commit empty branch"

Done with the branch Creation.

## now do the job

    vim index.html
    git add .
    git push # or `git push origin gh-pages`


## what to do after a reclone

    git clone ... # now run 'git br', you can not find 'gh-pages'
    git check origin/gh-pages -b gh-pages
    # now you have it
