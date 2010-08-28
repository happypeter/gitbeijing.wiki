## gource on ubuntu 10.04

apt-get install gource 

## 2008-01-31: Git is the next Unix
http://www.advogato.org/person/apenwarr/diary/371.html 

## linus flame C++
http://warp.povusers.org/OpenLetters/ResponseToTorvalds.html
## print a authors of this repo

    git log --format='%aN <%aE>' | awk '{arr[$0]++} END{for (i in arr){print arr[i], i;}}' | sort -rn | cut -d\  -f2-
    git log --format='%aN' | sort -u
    git shortlog -s|cut -c8-

