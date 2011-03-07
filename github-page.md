# How to creat github pages

##  Creat a empty branch named gh-pages 

    git symbolic-ref HEAD refs/heads/gh-pages
    git rm --cached -r .
    rm -rf * 
    rm .gitignore
    git commit --allow-empty -m "init commit empty branch"

So, I am done with the branch Creation.

## now just do the job

    vim index.html
    git add .
    git push ## no need to specify branch

## what to do after a reclone

    git clone ... # now run 'git br', you can not find 'gh-pages'
    git check origin/gh-pages -b gh-pages
    # now you have it
