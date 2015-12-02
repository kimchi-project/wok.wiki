Wok provides some few plugins as Git submodules located in the *src/wok/plugins* directory. Git submodules allow you to keep a second Git repository as a subdirectory of another Git repository. This lets you clone Kimchi (Virtualization Management plugin) and Ginger (System Administration plugin) repositories into your local Wok repository and keep your commits separate.

To work with any of these submodules, it's necessary execute some basic steps, specially if you are planning to develop to any of these submodules in a full environment. Let's use Ginger as the submodule repository as example. After you have cloned the Wok project, all submodules will be located in the *src/wok/plugins* path but all them as empty directories. To clone the Ginger source code, execute:

    $ cd src/wok/plugins/ginger
    $ git submodule init .
    $ git submodule update

This will populate the directory with the source code from the GitHub repository of Ginger project. However, when you add a submodule, Git stores in the main repository's index (Wok) the most recent commit of the submodule (Ginger, in our case). That means that as the code in the submodule’s repository updates, the same code will still be pulled on the repositories relying on the submodule. 

Using our example, Ginger most recent commit was the commit [84f36db](https://github.com/kimchi-project/ginger/commit/84f36dbbfe63869fa97cd68e9abdeaffdf1846d9) ("Update UI string related to FW update files", dated 2015-10-06) when added to the Wok repository's index as submodule. At the moment of writing of this HowTo, Ginger HEAD in it's GitHub repository was the commit [e7b1199] (https://github.com/kimchi-project/ginger/commit/e7b1199eade9493c3e324b6726f9a78ef4c302a0) ("Missing filesystem files", dated 2015-11-03), 7 commits ahead of 84f36db.

To update to most recent code, execute the following commands:

    $ git status
    HEAD detached at 84f36db
    nothing to commit, working directory clean
    $ git branch
    * (HEAD detached at 84f36db)
      master
    $ git checkout master
    Previous HEAD position was 84f36db... Update UI string related to FW update files.
    Switched to branch 'master'
    Your branch is up-to-date with 'origin/master'.
    $ git status
    On branch master
    Your branch is up-to-date with 'origin/master'.
    nothing to commit, working directory clean

At this moment, you have the most recent source code from the submodule's repository and you can work with plugins's code.

**ATTENTION**

You need pay attention with this process. Once you updated the submodule's HEAD (Ginger's HEAD of your local repository), this will reflect as a modification in the main repository's index (Wok's index) of your local repository. You can check this following the commands:

    $ cd ../../../../
    $ git status
    On branch master
    Your branch is up-to-date with 'origin/master'.
    Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git checkout -- <file>..." to discard changes in working directory)
    
        	modified:   src/wok/plugins/ginger (new commits)
    
    no changes added to commit (use "git add" and/or "git commit -a")

Since Wok project still don't a defined process to deal with submodules updates, let's be careful with committing this changes. :-D