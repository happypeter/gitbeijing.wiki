however, let Git produce with equal efficiency a single history showing the changes to an arbitrary set of files. For example, a subdirectory of the source tree plus an associated global header file is a very common case.  ---[wikipedia](http://en.wikipedia.org/wiki/Git_%28software%29)


<https://git.wiki.kernel.org/index.php/GitFaq#How_do_I_make_a_diff_between_two_arbitrary_files_in_different_revisions.3F>  --*NOT* what I want here

    git diff <commit1>:path/file <commit2>:otherpath/otherfile
