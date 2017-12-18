# Command Line tool in Mac

### Go to the folder
```
cd ~/desktop/exercise_files
```
### Create a folder
```
mkdir terminal
```
### List a folder
```
ls
```
### Remove a folder
```
rm -r terminal
```
### Clear the window
```
clear
```
# Git Basics
## Creating a repo
Using the Mac `Terminal`
``` command
cd ~/desktop
```
Creating a new folder
``` command
mkdir repos
```
Creating a folder inside `repos`
``` command
mkdir repos/git-basics
```

``` command
cd repos/git-basics
```
Show the path of current folder
``` command
pwd
```
Returns
```command
/Users/your_username/desktop/repos/git-basics
```
### Initialise Git
```
git init
```

Returns
``` command
Initialized empty Git repository in /Users/your_username/Desktop/repos/git-basics/.git/
```
_There are hidden configuration files created in this folder, you can't see it if the hidden files is not turned on._

## Checking current status
```
git status
```
Returns
```
On branch master

Initial commit

nothing to commit (create/copy files and use "git add" to track)
```
_This message means every thing is OK, but nothing to commit._

## Adding files
Copy files to the folders created last step `git-basics`.
Returns
```
git status
```



``` command
On branch master

Initial commit

nothing to commit (create/copy files and use "git add" to track)
server:git-basics kailiu$ git status
On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	_css/
	_scripts/
	index.html

nothing added to commit but untracked files present (use "git add" to track)
server:git-basics your_username$ 
```

``` command
git add index.html
```
There is no feed back of this command, and use `git status` to check.
Returns
``` git
On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	_css/
	_scripts/
	index.html

nothing added to commit but untracked files present (use "git add" to track)
server:git-basics kailiu$ git status
On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	_css/
	_scripts/
	index.html

nothing added to commit but untracked files present (use "git add" to track)
server:git-basics kailiu$ git add index.html
server:git-basics kailiu$ git status
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

	new file:   index.html

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	_css/
	_scripts/

server:git-basics kailiu$ 
```

If you want to add all `html` files
```
git add *.html
```
If you want to add all files,
```
git add .
```

Use `git status` and return
```
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

	new file:   index.html

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	_css/
	_scripts/

server:git-basics kailiu$ git add .
server:git-basics kailiu$ git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

	new file:   _css/main.css
	new file:   _scripts/modernizr-custom.js
	new file:   _scripts/respond.min.js
	new file:   _scripts/scripts.js
	new file:   _scripts/vendor/jquery-1.10.1.min.js
	new file:   _scripts/vendor/modernizr-2.6.2-respond-1.1.0.min.js
	new file:   index.html

server:git-basics kailiu$ 
```


## Make a commit
```
git commit
```
Return
```


# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
#
# On branch master
#
# Initial commit
#
# Changes to be committed:
#       new file:   _css/main.css
#       new file:   _scripts/modernizr-custom.js
#       new file:   _scripts/respond.min.js
#       new file:   _scripts/scripts.js
#       new file:   _scripts/vendor/jquery-1.10.1.min.js
#       new file:   _scripts/vendor/modernizr-2.6.2-respond-1.1.0.min.js
#       new file:   index.html
#
~                                                                               
~                                                                               
~                                                                               
~                                                                               
~                                                                               
~                                                                               
"~/Desktop/repos/git-basics/.git/COMMIT_EDITMSG" 17L, 493C
```

```
Initial commit


This is my initial commit in my new Git repo. It's going great so far!
# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
#
# On branch master
#
# Initial commit
#
```

To save the file in the terminal. Press the `esc` key on the keyboard and type `:wq`.


Return
```
[master (root-commit) 9c3796e] Initial commit
 7 files changed, 230 insertions(+)
 create mode 100755 _css/main.css
 create mode 100755 _scripts/modernizr-custom.js
 create mode 100755 _scripts/respond.min.js
 create mode 100755 _scripts/scripts.js
 create mode 100755 _scripts/vendor/jquery-1.10.1.min.js
 create mode 100755 _scripts/vendor/modernizr-2.6.2-respond-1.1.0.min.js
 create mode 100755 index.html
```
Create a plain text file `readme.txt`

Check `git status`

Return
```
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)

	readme.txt

nothing added to commit but untracked files present (use "git add" to track)
```

```
git add readme.txt
```

```
git status
```

Return

```
On branch master
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	new file:   readme.txt


```

```
git commit -m "added a readme file"
```
Return
```
[master 96d7f97] added a readme file
 1 file changed, 3 insertions(+)
 create mode 100644 readme.txt
```
## Modifying Files
The `index.html` is changed

Check `git status`

Return
```
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   index.html

no changes added to commit (use "git add" and/or "git commit -a")
```
> It shows that `index.html` has been changed.

## Checking differences
```
git diff
```
Return
```
diff --git a/index.html b/index.html
index 5829ef8..606de78 100755
--- a/index.html
+++ b/index.html
@@ -37,7 +37,7 @@ Modernizr.load([
        // test for media query support, if not load respond.js
     test : Modernizr.mq('only all'),
     // If not, load the respond.js file
-    nope : 'js/respond.min.js' 
+    nope : `_scripts/respond.min.js`
 }
 ]); 
 </script>
```
> It shows the difference between the old file and the new file.
The old file is `js/respond.min.js`, while the new file have been updated to `_scripts/respond.min.js`.
```
git add index.html
git diff
```
Return nothing.
```
git diff --staged
```
Return
```
diff --git a/index.html b/index.html
index 5829ef8..606de78 100755
--- a/index.html
+++ b/index.html
@@ -37,7 +37,7 @@ Modernizr.load([
        // test for media query support, if not load respond.js
     test : Modernizr.mq('only all'),
     // If not, load the respond.js file
-    nope : 'js/respond.min.js' 
+    nope : '_scripts/respond.min.js' 
 }
 ]); 
 </script>
```

```
git commit -m 'updated path for respond.js'
```
Return
```
[master fac6307] updated path for respond.js
 1 file changed, 1 insertion(+), 1 deletion(-)
```

```
git status
```
Return
```
On branch master
nothing to commit, working tree clean
```
## Creating a branch
```
git branch addfonts
```
> A branch is created. But it does not switch to the new branch, and it still work on the main branch. If check `git status`,

```
On branch master
nothing to commit, working tree clean
```
> It still on its mater branch.

## Switching Between Branches