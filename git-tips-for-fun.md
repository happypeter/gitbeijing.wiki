## print a authors of this repo

    git log --format='%aN <%aE>' | awk '{arr[$0]++} END{for (i in arr){print arr[i], i;}}' | sort -rn | cut -d\  -f2-
    git log --format='%aN' | sort -u
    git shortlog -s|cut -c8-

