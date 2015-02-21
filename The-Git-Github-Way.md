### Always pull first
Before you begin coding, first **pull** down the repo from GitHub:

    git pull origin master

### Committing your files
Every time you "commit" your files, git saves a version of the project at that time. It's like a pimped-out "save" button. To commit your files, you must first **stage** them. The files that are available for staging and committing are the files that you've worked on since the last commit. (To see what these files are, type ```git status```.) To stage files, do the following:

    git add <filename1> <filename2> <etc>

If you want to stage all of the files you've worked on, simply use the ```--all``` flag:

    git add --all

To **commit** your changes, proceed accordingly:

    git commit -m "<some informative message about the changes/edits/coding you've done>"


### Pushing your files

Now, committing your changes merely backs up your repo locally, i.e., on your computer. To get these changes onto GitHub, you have to **push** your repo.

    git push origin master

----

If you run into any snags (e.g., merge issues), give me a shoutout!
