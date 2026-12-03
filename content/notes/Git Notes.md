Git Notes

# Git

[Git ](https://git-scm.com/) is the distributed version control [system ](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control) (VCS). Nearly every developer in the world uses it to manage their code. It has quite a monopoly on VCS. Developers use Git to:
 - Keep a history of their code changes
 - Revert mistakes made in their code
 - Collaborate with other developers
 - Make backups of their code
 - And much more

# RTFM
One of the best parts of using Git is that all the [documentation ](https://git-scm.com/doc) is fantastic, but that wasn't always the case.
Git was known as being the most obtusely documented tool of all time, but fortunately, times have changed.

# Porcelain and Plumbing
In Git, commands are divided into high-level ("porcelain") commands and low-level ("plumbing") commands. The porcelain commands are the ones that you will use most often as a developer to interact with your code. Some porcelain commands are:
 - `git status`
 - `git add`
 - `git commit`
 - `git push`
 - `git pull`
 - `git log`

Don't worry about what they do yet, we'll cover them in detail soon. Some examples of plumbing commands are:
 - `git apply`
 - `git commit-tree`
 - `git hash-object`

We'll focus on the high-level commands because that's what you use 99% of the time as a developer, but we'll dip down into the low-level commands occasionally to really understand how Git works.

# Quick Config
We need to configure Git to contain your information. Whenever code changes, Git tracks who made the change. To ensure you get proper credit (or more likely, blame) for all the code you write, you need to set your name and email.

Git comes with a [configuration ](https://git-scm.com/docs/git-config) both at the global and the repo (project) level. Most of the time, you'll just use the global config.

Let's set your identity. Check if your `user.name` and `user.email` are already set using `config get` [https://git-scm.com/docs/git-config#Documentation/git-config.txt-get]:
```
git config get user.name

git config get user.email
```
If they aren't, set them using `config set` [https://git-scm.com/docs/git-config#Documentation/git-config.txt-set]. I recommend using your GitHub username and email.
```
git config set --global user.name "github_username_here"
git config set --global user.email "email@example.com"
```
Finally, let's set a default branch (we'll talk more about configs and branches later) so that we're all on the same page. Run:
```
git config set --global init.defaultBranch master
```
We're using `master` for now because it is Git's default, but later we'll change it to `main`, which is GitHub's default. Just bear with us for a second.
Make Sure It Worked
Your `~/.gitconfig` file is the file that stores your global Git configuration. View it:
```
cat ~/.gitconfig
```

# Config
The very first step of any project is to create a [repository ](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories). A Git "repository" (or "repo") represents a single project. You'll typically have one repository for each project you work on.

A repo is essentially just a directory that contains a project (other directories and files). The only difference is that it *also* contains a hidden `.git` directory. That hidden directory is where Git stores all of its internal tracking and versioning information for the project.

# Create a repository

Once your project directory, create a new Git repository:
```
git init
```
You should now have a hidden `.git` directory in your project directory. This means you've successfully created a new Git repository! 

# Status
A file can be in one of several states [https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository#_the_very_basics] in a Git repository. Here are a few important ones:
 - `untracked`: Not being tracked by Git
 - `staged`: Marked for inclusion in the next commit
 - `committed`: Saved to the repository's history

The `git status` command shows you the current state of your repo. It will tell you which files are untracked, staged, and committed.

# Staging
A new file which has been created it's *untracked*. We need to *stage it* (add it to the "index") with the `git add` [https://git-scm.com/docs/git-add] command before committing it later. Without staging, no files are included in the commit. Only the files you explicitly `git add` will be committed.
Here's the command:
```
git add <path-to-file | pattern>
```

# Commit
After staging a file, we can [commit ](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/about-commits) it.

A commit is a snapshot of the repository at a given point in time. It's a way to save the state of the repository, and it's how Git keeps track of changes to the project. A commit comes with a message that describes the changes made in the commit.

Here's how to `commit` [https://git-scm.com/docs/git-commit] all of your staged files:
```
git commit -m "your message here"
```

If you screw up a commit message, you can change it with the `--amend` flag. For example:
```
# Change the last commit message
git commit --amend -m "A: add contents.md"
```

# Git Log
A Git repo is a (potentially very long) list of commits, where each commit represents the *full state of the repository* at a given point in time.

The `git log` [https://git-scm.com/docs/git-log] command shows a history of the commits in a repository. This is what makes Git a version control system. You can see:
- Who made a commit
- When the commit was made
- What was changed

# A Commit Hash
Each commit has a unique identifier called a "commit hash". This is a long string of characters that uniquely identifies the commit. Here's an example of mine:
```
5ba786fcc93e8092831c01e71444b9baa2228a4f
```
For convenience, you can refer to any commit or change within Git by using the first `7` characters of its hash. For mine, that's `5ba786f`.
Notice that `git log` (assuming the log is long enough) starts an interactive pager. You can scroll through the log with the `arrow keys`, and exit by pressing `q`.
Run `git log` again, but this time use the `-n` and `--no-pager` options to limit the maximum number of commits shown, and more importantly, to run it without the interactive pager. E.g.:
```
git --no-pager log -n 10
```

# Different Hashes
My latest Git commit hash was:
```
5ba786fcc93e8092831c01e71444b9baa2228a4f
```
You may have noticed that even though we (you and I) both have the same content in our repositories, we have *different commit hashes*. While commit hashes are derived from their content changes, there's also some other stuff that affects the end hash. For example:
 - The commit message
 - The author's name and email
 - The date and time
 - Parent (previous) commit hashes

All this to say that hashes are *effectively* unique in practice. While SHA-1 collisions are possible under contrived conditions, you won't accidentally create two different commits with the same hash, and because they're generated automatically for you, you don't need to worry too much about what goes into them right now.
Note: Git uses a cryptographic hash function called SHA-1 to generate commit hashes.

# The Plumbing
So far we've been using Git in a "porcelain" manner. But to sate our insatiable curiosity, let's take a look at some of the "plumbing".

It's Just Files All the Way Down
All the data in a Git repository is stored directly in the (hidden) `.git` directory. That includes all the commits, branches, tags, and other objects we'll learn about later.
Git is made up of `objects` [https://git-scm.com/book/en/v2/Git-Internals-Git-Objects] that are stored in the `.git/objects` directory. A commit is just a type of object.

# The Object File
Let's take a look at what's inside this suspicious commit object file. If you try to `cat` the contents of the commit object file, you get a mess. The contents have been compressed to raw bytes!

## Cat File
Luckily, Git has a built-in plumbing command, `cat-file`, that allows us to see the contents of a commit without needing to futz around with the object files directly  (Use `-p` for `pretty-print`).
```
git cat-file -p <hash>
```

# Trees and Blobs
Now that we understand some of our plumbing equipment, let's get into the pipes. Here are some terms to know:

 - `tree`: git's way of storing a directory
 - `blob: git's way of storing a file
Here's what I got when I inspected my last commit:
```
> git cat-file -p 5ba786fcc93e8092831c01e71444b9baa2228a4f

tree 4e507fdc6d9044ccd8a4a3061324c9f711c4667d
author ThePrimeagen <the.primeagen@aol.com> 1705891256 -0700
committer ThePrimeagen <the.primeagen@aol.com> 1705891256 -0700

A: add contents.md
```
Notice that we can see:

 - The `tree` object
 - The `author`
 - The `committer`
 - The commit message
However, we cannot see the contents of the `contents.md` file itself! That's because the blob object stores it.

# Storing Data
Git stores an *entire snapshot* of files on a per-commit level. This was a surprise to me! I always assumed each commit only stored the changes made in that commit.

## Optimization
While it's true that Git stores entire snapshots, it does have some performance optimizations so that your `.git` directory doesn't get too unbearably large.

 - Git compresses and [packs ](https://git-scm.com/book/en/v2/Git-Internals-Packfiles) files to store them more efficiently.
 - Git deduplicates files that are the same across different commits. If a file doesn't change between commits, Git will only store it once.

# Git Config
Git stores author information so that when you're making a commit it can track *who* made the change. Here's how you might update your global Git [configuration ](https://git-scm.com/docs/git-config) (don't do this yet):
```
git config set --global user.name "ThePrimeagen"
git config set --global user.email "the.primeagen@aol.com"
```
Let's take the command apart:

 - `git config`: The command to interact with your Git configuration.
 - `set`: The subcommand to set a value – i.e., to add it if it doesn't already exist, or update it if it does.
 - `--global`: Flag stating you want this configuration to be stored globally in your `~/.gitconfig`. The opposite is `--local`, which stores the configuration in the *current repository only*.
 - `user`: The section.
 - `name`: The key within the section.
 - `"ThePrimeagen"`: The value you want to set for the key.

Git has a command to view the contents of your config:
```
git config list --local
```
You can also just view the contents of your local config file directly:
```
cat .git/config
```
Note: this course requires a git version of at least 2.46.0. In earlier versions of the Git CLI, the config interface used flags like `--get`, `--set`, and `--list`. Those older-style commands still work, but you may see deprecation warnings.


Note2: You can actually store any old data in your Git configuration. Granted, only certain keys are used by Git, but you can store whatever you want.

# Get
We've used list to see all the configuration values, but the get subcommand is useful for getting a single value.
```
git config get <key>
```
Keys are in the format `<section>.<keyname>`. For example:
 - `user.name`
 - `webflyx.ceo`

# Unset
The `unset` subcommand is used to remove a configuration value. For example:
```
git config unset <key>
```

# Duplicates
Typically, in a key/value store, like a Python dictionary, you aren't allowed to have duplicate keys. Strangely enough, *Git doesn't care*. To add multiple values the `--append` option must be used as in:
```
git config set --append webflyx.ceo "Carson"
```

## Unset All
The `unset --all` command is useful if you ever really want to *purge all instances* of a key from your configuration. Conversely, the `unset` subcommand by itself only works with a single instance of a key.
```
git config unset --all example.key
```

# Remove a Section
The `remove-section` subcommand is used to remove *an entire section* from your Git configuration. For example:
```
git config remove-section <section>
```

# Locations
There are several locations where Git can be configured. From more general to more specific, they are:

 - **system**: `/etc/gitconfig`, a file that configures Git for all users on the system
 - **global**: `~/.gitconfig`, a file that configures Git for all projects of a user
 - **local**: `.git/config`, a file that configures Git for a *specific project*
 - **worktree**: `.git/config.worktree`, a file that configures Git for *part of a project*

In my experience, 90% of the time you will be using `--global` to set things like your username and email. The other 9% of the time you will be using `--local` to set project-specific configurations. The last 1% of the time you *might* need to futz with system and worktree configurations, but it's extremely rare.

## Overriding
If you set a configuration in a more specific location, it will override the same configuration in a more general location. For example, if you set `user.name` in the local configuration, it will override the `user.name` set in the global configuration.
Note: the order from more generic to more particular is:

(is overloaded by all) system > global > loacl > worktree (overload all)

# What Is a Branch?
A Git [branch ](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell) allows you to keep track of different changes separately. For example, let's say you have a big web project and you want to experiment with changing the color scheme. Instead of changing the entire project directly (as of right now, our `master` branch), you can create a new branch called `color_scheme` and work on that branch. When you're done, if you like the changes, you can `merge` [https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging] the `color_scheme` branch back into the `master` branch to keep the changes. If you don't like the changes, you can simply delete the `color_scheme` branch and go back to the `master` branch.
To show the current branch use:
```
git branch
```

## Under the Hood
A branch is just a named pointer to a specific commit. When you create a branch, you are creating a *new pointer to a specific commit*. The commit that the branch points to is called the tip of the branch.

	O        O,X: commits
	|
	ˇ
	O-------->X
	|         |
	ˇ         ˇ
	O         X
   master     color
     ^          ^
     |__________|___ branch tips 

Because a branch is just a pointer to a commit, they're lightweight and "cheap" resource-wise to create. When you create 10 branches, you're not creating 10 copies of your project on your hard drive.

# Default Branch
We've been using Git's default `master` branch. Interestingly, GitHub (a website where you can remotely store Git projects) recently changed its default branch from `master` to `main`. As a general rule, I recommend using `main` as your default branch if you work primarily with GitHub, as we will.

## How to Rename a Branch
```
git branch -m oldname newname
```

To change the global Git [configuration ](https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration) to use `main` as the default branch one must set the `init.defaultBranch` key to `main`.
Note: Git config keys are case-insensitive, so `defaultBranch` and `defaultbranch` work the same. Git just prefers lowercase when displaying them.

# Visualizing Branches
Throughout the rest of this course, we will use text to represent branches and commits. For example:

		A - B - C  main

means a branch called main with 3 commits. C is the most recent commit (the tip), B is the previous commit, and A is the commit before that. To represent multiple branches, we'll use multiple lines:

		    D - E  other_branch
		  /
		A - B - C  main

# New Branch
You should already be on the `main` branch: your "default" branch. You can always check with `git branch`.

## Two Ways to Create a Branch
```
git branch my_new_branch
```
This creates a new branch called `my_new_branch`. The thing is, I rarely use this command because usually I want to create a branch and switch to it immediately. So I use this command instead:
```
git switch -c my_new_branch
```
The `switch` [command ](https://git-scm.com/docs/git-switch) allows you to switch branches. Including the `-c` flag tells Git to create a new branch and switch to it.

When you create a new branch, it uses the *current commit* you are on as the branch base. For example, if you're on your `main` branch with 3 commits, A, B, and C, and then you run `git switch -c my_new_branch`, your new branch will look like this:
			    _ my_new_branch
			   /
		A - B - C  main


My Note:
It is possible to create a new brach from a previous commit, not just the last one. To do so one hast to use the following command:
```
git switch -c <new_branch> <COMMITHASH>
```
where `COMMITHASH` is the hash of the old commit from which one wants to branch off. This hash can be obtained with `git log`. Notice that the first `7` characters of the hash are enough.

# Switching Branches
We talked about using `git switch` to change branches. There's another command that you'll certainly run into because it's been around for a long time and older developers are used to it: `git checkout`. `git switch` is a newer command that is meant to be more intuitive and user-friendly. It's recommended to use `git switch` over `git checkout` for simply switching branches. To switch to a branch called `prime`:
```
git switch prime

# or, the old way:
git checkout prime
```

# Upleveling Our Abilities
We'll use the `add_classics` branch to add a commit to the project without affecting the `main` branch. We'll be creating the following branch structure:

		          D    add_classics
		         /
		A - B - C      main

The `add_classics` branch will have all the commits from the `main` branch, plus a new commit.

# Log Flags
As you know, `git log` shows you the history of commits in your repo. There are a few flags I like to use from time to time to make the output easier to read.
The first is `--decorate`. It can be one of:

 - `short` (the default)
 - `full` (shows the full ref name)
 - `no` (no decoration)

`--decorate` is now automatically applied as of version 2.12.2. Here are more options you should know:

 - Run `git log --decorate=full`. You should see that instead of just using your branch name, it will show the full ref name. A [ref ](https://git-scm.com/book/en/v2/Git-Internals-Git-References) is just a pointer to a commit. All branches are refs, but not all refs are branches. 

 - Run `git log --decorate=no`. You should see that the branch names are no longer shown at all.

The last is `--oneline` [https://git-scm.com/docs/git-log#Documentation/git-log.txt---oneline]. This flag will show you a more compact view of the log. I use this one all the time, it just makes it so much easier to see what's going on.
```
git log --oneline
```

`git log --oneline --graph --all` shows a nice ASCII art representation of your commit history. See also `git log --graph` [docs ](https://git-scm.com/docs/git-log#Documentation/git-log.txt---graph) and `git log --all` [docs ](https://git-scm.com/docs/git-log#Documentation/git-log.txt---all).

# Git Files
Git stores all its information in files in the `.git` subdirectory at the root of your project, even information about branches. The "heads" (or "tips") of branches are stored in the `.git/refs/heads` directory. If you cat one of the files in that directory, you should be able to see the commit hash that the branch points to.

# Merge
"What's the point of having multiple branches?" you might ask. They're most often used to safely make changes without affecting your (or your team's) primary branch. However, once you're happy with your changes, you'll want to [merge ](https://git-scm.com/docs/git-merge) them back into the main branch so that they make their way into the final product. Let's say you're in a state where you have two branches, each with their own unique commits:

		A - B - C    main
		   \
		    D - E    other_branch

If you merge `other_branch` into `main`, Git combines both branches by creating a new commit that has both histories as parents. In the diagram below, `F` is a merge commit [https://git-scm.com/docs/git-merge#_true_merge] that has `C` and `E` as parents. `F` brings all the changes from `D` and `E` back into the `main` branch.

		A - B - C - F    main
		   \     /
		    D - E        other_branch


# Merge Commits
A merge commit is the result of merging two branches together. Let's say we start with this:

		A - B - C    main
		   \
		    D - E    vimchadsonly

And we merge `vimchadsonly` into `main` by running this while on `main`:
```
git switch main
git merge vimchadsonly
```
The merge will:

 1. Find the "merge base" commit, or "best common ancestor" of the two branches. In this case, `A`.
 2. Replay the changes from `main`, starting from the best common ancestor, into a new commit.
 3. Replay the changes from `vimchadsonly` onto `main`, starting from the best common ancestor.
 4. Records the result as a new commit, in our case, `F`.
 5. `F` is special because it has two parents, `C` and `E`.

After:

		A - B - C - F    main
		   \     /
		    D - E        vimchadsonly

Note: when merging you will be presented with a code editor to change the commit message.

Note 2: Your output from `git log --oneline --decorate --graph --parents` (aside from the hashes) should look something like:

*   89629a9 d234104 b8dfd64 (HEAD -> main) F: Merge branch 'add_classics'
|\
| * b8dfd64 fba0999 (tag: 5.8, add_classics) D: add classics
* | d234104 fba0999 (tag: 6.1) E: update contents
|/
* fba0999 1381199 (tag: 3.8, origin/master, origin/main, master) C: add quotes
* 1381199 a21228f (tag: 3.7) B: add titles.md
* a21228f A: add contents.md

Each asterisk `*` represents a commit in the repository. There are multiple commit hashes on each line because the `--parents` flag logs the parent hash(es) as well.

 - The first line, with these three hashes: `89629a9` `d234104` `b8dfd64` is our recent merge commit. The first hash, `89629a9` is the merge commit's hash, and the other two are the *parent commits*.
 - The next section is a visual representation of the branch structure. It shows the commits on the `add_classics` branch and the `main` branch before the merge. Notice that they both share a common parent.
 - The next two lines are just "normal" commits, each pointing to their parent.
 - The last line is the initial commit and therefore has no parent.

# Fast Forward Merge
The simplest type of merge is a fast-forward merge [https://git-scm.com/docs/git-merge#_fast_forward_merge]. Let's say we start with this:

		      C     delete_vscode
		     /
		A - B       main

And we run this while on `main`:
```
git merge delete_vscode
```
Because `delete_vscode` has *all the commits* that `main` has, Git automatically does a fast-forward merge. It just moves the pointer of the "base" branch to the tip of the "feature" branch:

		            delete_vscode
		A - B - C   main

Notice that with a fast-forward merge, **no merge commit is created** [https://git-scm.com/docs/git-merge#_true_merge].

This is a common workflow when working with Git on a team of developers:

 1. Create a branch for a new change
 2. Make the change
 3. Merge the branch back into `main` (or whatever branch your team dubs the "default" branch)
 4. Remove the branch
 5. Repeat

# Delete branch

To delete a branch use:
```
git branch -d <branch_name>
```

To delete a branch locally while in a different branch use:
```
git branch -D branch_name
```
`-D` is the shortcut for `--delete --force`.

# Fast Forward Commit
Here's a diagram of a fast-forward merge [https://git-scm.com/docs/git-merge#_fast_forward_merge]. Before:

		      C     other_branch
		     /
		A - B       main

After `git merge other_branch`:

            other_branch
A - B - C   main

Notice that no merge commit [https://git-scm.com/docs/git-merge#_true_merge] is created.

# Rebase
"[Rebase ](https://git-scm.com/docs/git-rebase) vs [Merge ](https://git-scm.com/docs/git-merge)" is one of the most hotly debated topics in the Git world. A lot of the discussions you'll see online come down to the fact that many developers (yes, even professionals) don't understand the purpose of rebase and use it incorrectly, causing a bunch of Git havoc, and then blame the rebase command.

# Visualizing Rebase
Say we have this commit history:

		A - B - C    main
		   \
		    D - E    feature_branch

We're working on `feature_branch`, and want to bring in the changes our team added to `main` so we're not working with a stale branch. We could merge `main` into `feature_branch`, but that would create an additional merge commit. Rebase avoids a merge commit by replaying the commits from `feature_branch` on top of `main`. After a rebase, the history will look like this:

		A - B - C         main
		         \
		          D - E   feature_branch

# Run Rebase
To use rebase to bring changes from `main` onto a current branch (let's pretend we're on one called `jdsl`), we would run this while on the `jdsl` branch:
```
git rebase main
```
This will do the following:

 - Identify the latest commit from `main` and use it as the temporary new base for the rebase process
 - Replay each commit from `jdsl` one at a time onto this temporary location
 - Update the `jdsl` branch to point to the last replayed commit in the temporary location, making this the new permanent `jdsl`.
 - The rebase does not affect the `main` branch; `jdsl` now includes all changes from `main`.

# When to Rebase
`git rebase` and `git merge` are different tools.

An advantage of merge is that it preserves the true history of the project. It shows when branches were merged and where. One disadvantage is that it can create a lot of merge commits, which can make the history harder to read and understand.
A linear history is generally easier to read, understand, and work with. Some teams enforce the usage of one or the other on their `main` branch, but generally speaking, you'll be able to do whatever you want with your own branches.

## Warning
You should *never rebase a public branch* (like `main`) onto anything else. Other developers have it checked out, and if you change its history, you'll cause a lot of problems for them. However, with your own branch, you can rebase onto other branches (including a public branch like `main`) as much as you want.

# Undoing Changes
One of the major benefits of using Git is the ability to undo changes. There are a lot of different ways to do this, but first, we'll start by going back in the commit history without discarding changes.

My Note: to add leftover files (or to change their contents) to the last commit:
```
git add <changed files>
git commit --amend --no-edit
```
this will amend the last commit with the new files/modifications. The `--no-edit` allows to keep the same commit message. 

## Git Reset Soft
The git [reset ](https://git-scm.com/docs/git-reset) command can be used to undo the last commit(s) or any changes in the index (staged but not committed changes) and the worktree (unstaged and not committed changes).
```
git reset --soft COMMITHASH
```
The `--soft` option is useful if you just want to go back to a previous commit, but keep all of your changes. Committed changes will be uncommitted and staged, while uncommitted changes will remain staged or unstaged as before.

## Git Reset Hard
With a soft reset, we undid a commit but kept the changes. If we don't want to keep the changes use an hard reset. Here's how to reset those changes:
```
git reset --hard COMMITHASH
```
The `--hard` flag makes your working directory and staging area match the specified commit exactly, discarding any local changes. This is useful if you just want to go back to a previous commit and discard all the changes.

## Reset to a Specific Commit
If you want to reset back to a specific commit, you can use the `git reset --hard` command and provide a commit hash. For example:
```
git reset --hard a1b2c3d
```
This will reset your working directory and index to the state of that commit, and *all* the changes made after that commit are lost forever.

## Danger
Be careful, this command can be **very dangerous**. If you were to simply delete a committed file, it would be trivially easy to recover because it is tracked in Git. However, if you used `git reset --hard` to undo committing that file, it would be **deleted for good**. Always be careful when using `git reset --hard`. It's a powerful tool, but it's also a dangerous one.

# Undoing Commits Safely
When working with Git, it’s common to make a commit you want to change or undo. The goal is often to move the branch pointer back to an earlier commit while controlling what happens to your staged changes and working directory.

## Key Commands

 - `git log` – shows commit history so you can see commit messages and hashes
 - `git reset` – moves the current branch pointer to another commit, and can also affect the staging area and working directory depending on the mode

Common `git reset` modes:

 * `git reset --soft <commit>`
    - Moves `HEAD` to <commit>
    - Keeps all changes from newer commits staged
 * `git reset --mixed <commit>` (default)
    - Moves HEAD to <commit>
    - Keeps changes in the working directory, but unstages them
 * `git reset --hard <commit>`
    - Moves `HEAD` to <commit>
    - Discards changes in both the staging area and working directory


# Git Remote
Often our frenemies (read: coworkers) make code changes that we need to begrudgingly accept into our pristine bug-free repos.  This is where the "distributed" in "distributed version control system" comes from. We can have "remotes," which are just external repos with *mostly* the same Git history as our local repo.
When it comes to Git (the CLI tool), there really isn't a "central" repo. GitHub is just someone else's repo. Only by convention and convenience have we, as developers, started to use GitHub as a "source of truth" for our code.

# Adding a Remote
In git, another repo is called a "remote." The standard convention is that when you're treating the remote as the "authoritative source of truth" (such as GitHub) you would name it the "origin". By "authoritative source of truth" we mean that it's the one you and your team treat as the "true" repo. It's the one that contains the most up-to-date version of the accepted code.
To add a remote repo use:
```
git remote add <name> <uri>
```
Here `uri` can be arelative path to the remote repo (or an url) and `name` is usually `origin` to represent a "source of truth".

My Note: to get the url of a remote repo use:
```
git remote get-url <name>
```
where `name` is the name used to indicate the remote repo (usually `origin`)

# Fetch
Adding a remote to our Git repo does not mean that we automagically have all the contents of the remote. First, we need to fetch the contents.
To bring the remote `webflyx` repo's info into our `webflyx-local` repo, we have to fetch it. To do this use:
```
git fetch
```
This downloads copies of all the contents of the `.git/objects` directory (and other bookkeeping information) from the remote repository into your current one.

Note: Just because we fetched all of the metadata from the remote `webflyx` repo doesn't mean we have all of the files. Indeed after a `fetch` there are no commits.

# Log Remote
The `git log` command isn't only useful for your local repo. You can log the commits of a remote repo as well!
```
git log [<remote>/<branch>]
```
For example, if you wanted to see the commits of a branch named `primeagen` from a remote named `origin` you would run:
```
git log origin/primeagen
```

# Merge
Just as we merged branches within a single local repo, we can also merge branches between local and remote repos:
```
git merge [<remote>/<branch>]
```
For example, if you wanted to merge the `primeagen` branch of the remote origin into your local `main` branch, you would run this inside the local repo while on the `main` branch:
```
git merge origin/primeagen
```

# Add remote Origin

To add a GitHub remote origin use:
```
git remote add origin https://github.com/your-username/webflyx.git
# or if using SSH:
git remote add origin git@github.com:your-username/webflyx.git
```
where `your-username` is the Github.com username. In case of mistake the url can be changed via:
```
git remote set-url origin <new_url>
```

To chack that everything is ok use:
```
git ls-remote
```

# Git Push
The `git push` command pushes (sends) local changes to any "remote" - in our case, GitHub. For example, to push our local `main` branch's commits to the remote origin's main branch we would run:
```
git push origin main
```
You need to be authenticated with the remote to push changes.

## Alternative Options
You can also push a local branch to a remote with a different name:
```
git push origin <localbranch>:<remotebranch>
```
It's less common to do this, but nice to know.

You can also **delete** a remote branch by pushing an empty branch to it:
```
git push origin :<remotebranch>
```

# Pull
Fetching is nice, but most of the time we want the actual file changes from a remote repo, not just the metadata. To do so use:
```
git pull [<remote>/<branch>]
```
For example to pull an update from a remote repo (`origin`) into the `main` branch use:
```
git pull origin main
```
Note tha the `[...]` syntax means that the bracketed `remote` and `branch` are optional. If you execute `git pull` *without anything* specified it will pull your *current branch* from the remote repo.

My Note: to make sure git will merge on a pull use 
```
git config set pull.rebase false 
```

# Pull Requests
Imagine a central (remote) GitHub repo with a team contributing code to it. Each one commits their work locally and pushes it directly to the GitHub repo's `main` branch. If it sounds like an easy way to have a broken mess of a codebase, it's because it is!
This is why developers merge branches on GitHub through 'pull requests' [https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests]. On GitHub, a pull request is a way to propose changes, typically to the rest of your team, or to the maintainer of a project you're contributing to.

Pull requests allow team members to see what changes are being proposed and to discuss them before they are merged into the main codebase.

# Merge Pull Request
In a typical team workflow, you would ask a team mate to review your pull request. If they approve of the changes, they would approve the pull request, and you'd be clear to merge. We're the dictators of our own repo however, so no need to wait for approval!



# 'Typical' workflow

 1. Make a new branch and update the files on the local repo
 2. Stage the new files and commit them locally
 3. push the updates to the remote origin together with the new branch (`git push origin <new_brach>`)
 4. on Github create a new 'Pull Request' comparing the remote branch with the newly created one

# Example Workflow

## Keep Stuff on GitHub
Keep all serious projects on GitHub. That way if my computer explodes, I have a backup, and if I'm ever on another computer, I can just clone the repo and get back to work.

## Rebase vs. Merge
Configure Git to **rebase by default on pull**, rather than merge so I keep a linear history. If you want to do the same, you can add this to your global Git config:
```
git config set --global pull.rebase true
```

## Example Solo Workflow
When working by yourself, usually stick to a single branch, `main`. Mostly use Git on solo projects to keep a backup remotely and to keep a history of changes. Only rarely use separate branches. This are the steps:

 1. Make changes to files
 2. Stash changes: `git add .` (or `git add <files>` if I only want to add specific files)
 3. Commit changes locally: `git commit -m "a message describing the changes"`
 4. Push changes to remote `origin`: `git push origin main`

It really is that simple for most solo work. `git log`, `git reset`, and some others are, of course, useful from time to time, but the above is the core.

## Example Team Workflow
When you're working with a team, Git gets a bit more involved (and we'll cover more of this in part 2 of this course). Here's what I do:

 1.  Update local `main` branch with `git pull origin main`
 2.  Checkout a new branch for the changes I want to make: `git switch -c <new_branch>`
 3.  Make changes to files
 4.  Stash changes: `git add .`
 5.  Commit changes: `git commit -m "a message describing the changes"`
 6.  Push changes to remote origin `git push origin <new_branch>` (Push to the `new_branch`, not `main`)
 7.  Open a pull request on GitHub to merge changes into `main`
 8.  Ask a team member to review my pull request
 9.  Once approved, click the "Merge" button on GitHub to merge my changes into main
 10. Delete `new_branch`, and repeat with a new branch for the next set of changes

# Gitignore
As you've seen, it's pretty normal to use the following workflow from the top level of your repo:

 1. `git add .`
 2. `git commit -m "some message here"`
 3. `git push origin main`

A problem arises when we want to put files in our project's directory, but we don't want to track them with Git. **A `.gitignore` file solves this** [https://git-scm.com/docs/gitignore]. For example, if you work with Python, you probably want to ignore automatically generated files like `.pyc` and `__pycache__`. If you are building a server, you probably want to ignore `.env` files that might hold private keys. If you (I'm sorry) work with JavaScript, you might want to ignore the `node_modules` directory. Here's example contents of a `.gitignore` file, which exists at the root of a repo:
```
node_modules
.env
```
This will ignore every path containing `node_modules` as a "section" (directory name or file name). It ignores:
 - `node_modules/code.js`
 - `src/node_modules/code.js`
 - `src/node_modules`

It does not ignore:
 - `src/node_modules_2/code.js`
 - `env/node_modules_3`
 - `src/node_modules.js`

This will also ignore the `.env` file preventing you from committing sensitive environment variables (like API keys, DB credentials, etc.) ...cause that would be bad.

# Nested Gitignore
Your `.gitignore` file does not necessarily need to be at the root of your project. It's fairly common to have multiple `.gitignore` files in different directories throughout a project. A nested `.gitignore` file only applies to the directory it's in and its subdirectories. Let's say you have the following setup:
```
src/
├── assets/
│   ├── .gitignore
|   ├── cover_art.jpg
│   └── onlydevs.png
├── main.py
├── tests.py
├── venv/
│   └── bin/
|       ├── activate
│       └── python
.gitignore
```
Here are the contents of src/assets/.gitignore:
```
onlydevs.png
main.py
```
Here are the contents of the root .gitignore:
```
venv/bin/activate
```

# Patterns
It would be rough if `.gitignore` files only accepted exact filepath section names. Luckily, they don't! Let's go over some of the most common patterns.

## Wildcards
The `*` character matches any number of characters except for a slash (`/`). For example, to ignore all `.txt` files, you could use the following pattern:
```
*.txt
```
This would ignore files like `/princess_diaries.txt` and `/contacts/your_mom.txt` since they're both `.txt` files.

## Rooted Patterns
Patterns starting with a `/` are anchored to the directory containing the `.gitignore` file. For example, this would ignore a `main.py` in the root directory, but not in any subdirectories:
```
/main.py
```
This ignores `/main.py` but not `/src/main.py` since `/src` is a subdirectory.

# Negation
You can negate a pattern by prefixing it with an exclamation mark (`!`). For example, to ignore all `.txt` files except for `important.txt`, you could use the following pattern:
```
*.txt
!/important.txt
```
This would not ignore `/important.txt`, but would ignore `/self_affirmations/important.txt`.

## Comments
You can add comments to your `.gitignore` file by starting a line with a `#`. For example:
```
# Ignore all .txt files
*.txt
```
Comments are especially helpful when doing something unconventional or complex, especially when collaborating.

## Order Matters
The order of patterns in a `.gitignore` file determines their effect, and **patterns can override each other**. For example:
```
temp/*
!temp/instructions.md
```
Everything in the `temp/` directory would be ignored except for `instructions.md`. If the order were reversed, `instructions.md` would be ignored. You can read more about the patterns that are available in the official documentation [https://git-scm.com/docs/gitignore#_pattern_format].

# What to Ignore
We've talked about how to ignore files, but the deeper question is *what* should you ignore? Here are some rules of thumb for coding projects:

 1. Ignore things that can be generated (e.g. compiled code, minified files, etc.)
 2. Ignore dependencies (e.g. `node_modules`, `venv`, `packages`, etc.)
 3. Ignore things that are personal or specific to how you like to work (e.g. editor settings)
 4. Ignore things that are sensitive or dangerous (e.g. `.env` files, passwords, API keys, etc.)

# Remove files
If you accidentally staged or committed `advert.html`, adding it to the `.gitignore` file won't remove it from the repository. You'll need to remove it manually (at which point it will continue to be ignored going forward):
```
git rm --cached advert.html
```

# Undo commits
To undo a commit use:
```
git reset --soft HEAD~1
```
Since the `--soft` option is specified the changes performed on the files are kept (as `git status` confirm). If one wants to delete the changes the `--hard` option must be used.

# Creating a Fork
You need your own copy of the `megacorp` starter repo! It will be used for the rest of the course. A [fork ](https://docs.github.com/en/get-started/quickstart/fork-a-repo) is a copy of a repository. Forking a repository allows you to freely experiment with changes without affecting the original project.

# What Is a Fork?
We created a fork of the official MegaCorp™ repo inside your GitHub account. It's a copy of the original that you can modify without affecting the original. You may have noticed that there is no manual entry for `git fork`.

Why? Forking is not a Git operation, but it is a feature offered by many Git hosting services such as GitHub, [GitLab ](https://gitlab.com/), and [Bitbucket ](https://bitbucket.org/). Those services "fork" a repo by creating a new copy of the repo and associating it as a "fork" of the original. It's quite literally just a copy that is linked to the original via some metadata.

# Clone a repository 
To clone down your fork of the Megacorp repository, that is, the one in your GitHub namespace (not bootdotdev) using:
```
git clone https://github.com/yourusername/megacorp
```

Note: Disable RERERE
Before we can dive into the course, we need to make sure the `rerere` feature is disabled. We'll learn what `rerere` does later in the course, but until then, we're not ready to use it. Disable the `rerere` feature by running the following command within your repo:
```
git config set --local rerere.enabled false
```
And just to be sure, delete any previous `rerere` resolutions from the *root of your repo*:
```
rm -rf .git/rr-cache
```

# PRs from a Fork
When you fork someone's repository on a platform like GitHub, you get a copy of the repository in your account. This is the standard way to contribute to someone else's open-source project. The steps are typically:

 1. Fork their repo into your account
 2. Clone your fork to your local machine
 3. Create a new branch (let's call it `your_feature`)
 4. Make changes
 5. Commit and push changes to your fork's remote `your_feature` branch
 6. Create a pull request to `original_owner/repo` `main` from `your_username/repo` `your_feature`

Then the original owner can review your changes. If they like them, they can merge the changes straight from your fork into their repository.

# Head
You'll see a big scary word in the Git world called `HEAD` [https://git-scm.com/book/en/v2/Git-Internals-Git-References#ref_the_ref]. Branches are references to commits, and `HEAD` is a reference to the branch you're currently on. All this to say, in Grug speak:
```
HEAD mean where me at now
```
For example, you should be on the `main` branch of your local clone of your fork of the official MegaCorp™ repo. Which means, `HEAD` is pointing to the `main` branch. Like all things in `.git`'s internals, `HEAD` is just stored in a file.

# Reflog
The `git reflog` [command ](https://git-scm.com/docs/git-reflog) (pronounced ref-log, not re-flog) is kinda like `git log` but stands for "reference log" and specifically logs the changes to a "reference" that have happened over time.
Reflog uses a different format to show the history of a branch or `HEAD`: one that's more concerned with the number of steps back in time. For example:

		reflog	meaning
		HEAD@{0}	where HEAD is now
		HEAD@{1}	where HEAD was 1 move ago
		HEAD@{2}	where HEAD was 2 moves ago
		HEAD@{3}	where HEAD was 3 moves ago

Note: ref log tracks references' history (e.g. how HEAD changes with time) this means that it can be used to recover `reset` (deleted( commits (even when the `--hard` option is used)

# Deleted Branch Recovery
Have you ever:
 1. Shipped a bug to production (`main` branch)
 2. Created a new branch to fix the bug (`fix-bug`)
 3. Fixed the bug and committed the changes
 4. Switched back to `main`
 5. Accidentally deleted the `fix-bug` branch

Yeah, me neither...
So, you've deleted your branch that had a unique commit on it. All is lost! *Or is it?* Remember when I mentioned that `git reflog` keeps track of where all of your references have been? Well, it's time to put that to the test.

Example:
 - Use `git reflog` to look at where your HEAD has been. Find the commit hash that corresponds to the "slander" change that we lost.
 - Remember the `git cat-file -p` [command ](https://git-scm.com/docs/git-cat-file)? Provide it the short commit hash from the reflog.
 - Use the `tree` hash from the commit to find the `blob` hash for the `slander.md` file.
 - Use it one last time to print the contents of the deleted file.
 - Recreate the `slander.md` file in the root of the repo with the same text.
 - Commit that file with a message: B: recovery

# Deleted Branch Recovery Using Merge
Using Git internals is exceptionally inconvenient. We had to copy/paste and use the `cat-file` command 3 times! I would not recommend doing it that way, but I wanted to drive home the point that you can always drop down to the plumbing commands if needed.

There is a better way. The `git merge` [command ](https://git-scm.com/docs/git-merge) actually takes a "commitish" as an argument:
```
git merge <commitish>
```
A "commitish" is something that looks like a commit (branch, tag, commit, HEAD@{1})
In other words instead of:
```
git reflog # find the commit sha at HEAD@{1}
git cat-file -p <commit sha>
git cat-file -p <tree sha>
git cat-file -p <blob sha> > slander.md
git add .
git commit -m "B: recovery"
```

We could have just done:
```
git merge HEAD@{1}
```

# Merge Conflicts
A merge conflict occurs when two commits **modify the same line** and Git can't automatically decide which change to keep and which change to discard.
Consider the following commit history:

		    C     feature
		  /
		A - B     main

The `main` branch has a file with these lines:
```
package main

func isNice(num int) bool {
    return num == 69 // commit B changed this line
}
```
While `feature` has:
```
package main

func isNice(num int) bool {
    return num == 420 // commit C changed this line
}
```
If we merge `feature` into `main`, Git will detect that the `return` line was changed in both branches independently: which creates a `conflict` [https://git-scm.com/docs/git-merge#_how_to_resolve_conflicts].
When a conflict happens (usually as the result of a `merge` or `rebase`) Git will prompt you to **manually** decide which change to keep. It's okay when the same line is modified in one commit, and then again in a later commit. The problem arises when the same line is modified in two commits that aren't in a parent-child relationship.

# Merge with Conflicts
Merge
Conflicting changes on two different branches is not a problem. The problem only arises when you try to merge those branches. When you do, Git will detect the conflict and ask you to resolve it.
Example:
It was Greg who merged his new customer data into `main` (commit D) while you were working on your new customer data in the `add_customers` branch (commit C). Because his change made it into `main` first it's up to you to resolve the conflict.

Now, because your manager is a luddite that "learned to code" before version control was invented, he's asked you to use `merge` instead of `rebase`.
 - Switch to your `add_customers` branch.
 - Merge `main` into it. You should get a scary message about a conflict:
```
Automatic merge failed; fix conflicts and then commit the result.
```
Run `git status` to confirm that you're in a conflict. You should see something like:
```
You have unmerged paths.
  (fix conflicts and run "git commit")
```

## Edit the File To Solve the Conflict
Resolving conflicts is a manual process. When they happen, Git marks the conflicted files and asks you to resolve the conflict by editing the files in your editor.
Example:

Open the `customers/all.csv` file in your editor. You should see a nasty bit of text that looks like this:
```
first_name,last_name,company,title
<<<<<<< HEAD
karson,yummy,intercooler,ceo
=======
jayson,gross,htmz,contributor
>>>>>>> main
```
Your editor might even highlight the conflict markers to make it easier to see, but at the end of the day, it's just text. The top section, between the `<<<<<<< HEAD` and `=======` lines, is our branch's version of the file. The bottom section, between the `=======` and `>>>>>>> main` lines, is the version of the file that's on the `main` branch.
In many cases, you might want to keep one change and discard the other. That's common when you're dealing with code changes. In this case, we're dealing with content, so we want to keep both changes.

## Resolution
After manually editing any conflicting files (sometimes it's more than one file or more than one section of a file) you need to simply `add` and `commit` the changes. This tells Git that you've resolved the conflict and it can continue with the merge.
Note:
Git will let you commit conflict markers, so check you removed them all before you continue with a merge.

# Resolution II

## Git Terminology
Last time, we manually edited the conflicting files. This time, let's use Git's built-in merge resolution tools. It makes use of the terms "ours" and "theirs" to refer to the branches being merged. In a merge conflict:

 - "Ours" refers to the branch you are on (merging into)
 - "Theirs" refers to the branch being merged
E.g.
```
# you're on the "ours" branch, the "theirs" branch is "their_branch"
git merge their_branch
```
## Checkout Conflict
We've *manually* edited files to resolve conflicts, but it turns out Git has some built-in tools to help us out.

The `git checkout` [command ](https://www.git-scm.com/docs/git-checkout) can checkout the individual changes during a merge conflict using the `--theirs` or `--ours` flags.

 - `--ours` will overwrite the file with the changes from the branch you are currently on and merging into
 - `--theirs` will overwrite the file with the changes from the branch you are merging into the current branch
E.g.
```
git checkout --theirs path/to/file
```

# Rebase Conflicts
Full disclosure: a lot of `rebase`'s bad rep comes from conflicts! Fear not. It's nothing you can't handle with just a smidge of practice. Rebasing feels scarier because it rewrites Git history, which means if you're not careful, you can **lose work in an unrecoverable way**. But as long as you understand what's going on, it will make your (and your team's) Git history cleaner and easier to understand.

In the "real world," what happens most often is:

 1. You switch to a new branch, say `fix_bug`, which is a copy of `main`.
 2. While you're fixing the bug, someone else merges their changes into `main`.
 3. You fix the bug, and it so happens that you edited the same files (and lines) that the other person did.
 4. You open a Pull Request to merge (or rebase) `fix_bug` into `main`, then Git tells you there's a conflict.
 5. You resolve the conflict on your branch.
 6. You complete the Pull Request with the conflict resolved.

If when you `rebase` there are conflicts git does "odd" things. While you should get a conflict, you might also notice something... odd. 

This time, the `HEAD` pointer contains `main`'s changes rather than `banned`'s (the new brach)! That's because `rebase` checks out the source branch, in this case `main`, so it can then replay the changes from `banned` on top of it.

Note:
If you had merged `main` instead of using `rebase`, `HEAD` would still point to `banned` because git doesn't switch branches under-the-hood during a merge. However, you kinda need to think in reverse with `rebase`... `--theirs` represents the `banned` branch which, in reality, is usually "our" changes.

Moreover, if you run `git branch` you'll notice that you're not on a branch!. You should see something like this:
```
* (no branch, rebasing banned)
  banned
  main
```
Because you're in the middle of a rebase, you're in a special state called "detached HEAD." This is a temporary state that allows you to resolve the conflict before you continue the rebase.

# Resolve the Conflict
The same `git checkout --theirs` and `git checkout --ours` commands we used with `merge` can be used to resolve conflicts during a rebase.

Note:
In a merge, `--ours` refers to your current branch, but in a rebase, `--ours` refers to the branch you're rebasing onto.

Once you've edited the file, `add`, but **do not commit the changes**. With rebase conflicts, unlike merge conflicts, we don't `commit` to resolve the conflict. Instead, we `--continue` the rebase.
Run 
```
git rebase --continue 
```
to continue the rebase.

## Deleted Commit

Here is what happened during our rebase conflict resolution:

 1. We started a rebase of `banned` onto `main`, meaning we're rewriting the
history of `banned` to include all the changes from `main`.

 2. We effectively removed all the changes from the `I` commit (the commit in `banned` with conflicts) by choosing to keep the changes from `main` instead of `banned`.

 3. We continued the rebase, and Git realized that the `I` commit was pointless, and because we're rewriting history anyway, it just removed it.

If our changes had been more complicated, say we had kept *some* of the changes from the `I` commit, and overwritten others, then Git would have kept the `I` commit in the history.

# Repeat Resolution Setup
A common complaint about rebase is that there are times when you may have to manually resolve the same conflicts over and over again. This is especially prevalent when you have a long-running feature branch, or even more likely, multiple feature branches that are being rebased onto `main`.

## RERERE to the Rescue
The `git rerere` [https://git-scm.com/book/en/v2/Git-Tools-Rerere] functionality is a bit of a hidden feature. The name stands for “reuse recorded resolution” and, as the name implies, it allows you to ask Git to remember how you’ve resolved a hunk conflict so that the next time it sees the same conflict, Git can resolve it for you automatically.
In other words, if enabled, `rerere` will remember how you resolved a conflict (applies to rebasing but also merging) and will automatically apply that resolution the next time it sees the same conflict. Pretty neat, right?

Note:
Once a resolution has been recorded and a similar conflict happens if the recorded solution is acceptable the only thing one should do is to stage the changes and let the rebase to continue.

## Accidental Commit
You know how with `merge` conflicts you *commit* the resolution, but with `rebase` conflicts you `--continue` the resolution? I cannot tell you how many times I have accidentally committed the resolution of a rebase conflict...

## How to Undo the Screw-Up
If you accidentally commit the resolution of a rebase conflict, just:
```
git reset --soft HEAD~1
```
The `--soft` [flag ](https://git-scm.com/docs/git-reset#Documentation/git-reset.txt---soft) will keep your changes, and just undo the commit. Then you can simply `--continue` the rebase as normal.

# Squashing
Every dev team will have different standards and opinions on how to use Git. Some teams require all pull requests to contain a single commit, while others prefer to see a series of small, focused commits. If you join a team that prefers a single commit, you will need to know how to "squash" your commits together. To be fair, even if you don't need a single commit, squashing is useful to keep your commit history clean.

## What Is Squashing?
It's exactly what it sounds like. We take all the changes from a series of commits and squash them into a single commit.

## How to Squash
Perhaps confusingly, squashing is done with the `git rebase` command! Here are the steps to squash the last `n` commits:

 1. Start an interactive rebase with the command `git rebase -i HEAD~n`, where `n` is the number of commits you want to squash.
 1. Git will open your default editor with a list of commits. Change the word `pick` to `squash` for all but the first commit.
 1. Save and close the editor.

The `-i` flag stands for "interactive," and it allows us to edit the commit history before Git applies the changes. `HEAD~n` is how we reference the last `n` commits. `HEAD` points to the current commit (as long as we're in a clean state) and `~n` means "n commits before HEAD."

## Why Does Rebase Squash?
Remember, rebase is all about replaying changes. When we rebase onto a specific commit (`HEAD~n`), we're telling Git to replay all the changes from the current branch on top of that commit. Then we use the interactive flag to "squash" those changes so that rebase will apply them all in a single commit.

# Force Push
We squashed `main` which means that because our *remote* `main` branch on GitHub has commits that we removed, `git` won't allow us to push our changes because they're totally out of sync.

The `git push` [https://git-scm.com/docs/git-push] command has a `--force` flag that allows us to overwrite the remote branch with our local branch. It's a very dangerous (but useful) flag that overrides the safeguards and just says "make that branch the same as this branch."
```
git push origin main --force
```

# Squashing PRs
So we did a weird thing (squash commits on `main`), now let's do the common thing: squash all the commits on a feature branch for a `pull request`. If your team prefers single-commit-pull-requests, this will likely be your workflow:

 1. Create a new branch off of `main`.
 2. Go about your work on the feature branch making commits as you go.
 3. When you're ready to get your code into `main`, `squash` all your commits into a single commit.
 4. `Push` your branch to the remote repository.
 5. Open a `pull request` from the feature branch into `main`.
 6. `Merge` the `pull request` once it's approved.

# Stash
You've been at MegaCorp™ for a while now (3 whole days!). And to your mother's surprise, you're still employed. Here's the workflow you've been using as a junior developer:

 1. Commit some changes on your feature branch
 1. Open a pull request from your feature branch to `main`
 1. Checkout a new feature branch and start on the next task

Today however is a big day. The customers are complaining about a critical bug and the CEO saw you first. She's asked you to drop everything and fix it immediately... but you've got a bunch of unstaged changes that you're not ready to commit yet, and that you don't want to lose. What do? Many Git n00bs would create a second clone of the repo at this point (a huge mistake). You're better than that.

## Git Stash
The `git stash` [command ](https://git-scm.com/docs/git-stash) records the current state of your working directory and the index (staging area). It's kinda like your computer's copy/paste clipboard. It records those changes in a safe place and reverts the working directory to match the `HEAD` commit (the last commit on your current branch). To stash your current changes and revert the working directory to match `HEAD`:
```
git stash
```
To list your stashes:
```
git stash list
```

## Pop
`Stash` has a few options, but the ones that you will use most are:
```
git stash
git stash pop
git stash list
```
The `pop` command will (by default) apply your most recent stash entry to your working directory and remove it from the stash list. It effectively undoes the `git stash` command. It gets you back to where you were.

## What Is the Stash
The `git stash` command stores your changes in a stack (LIFO) data structure. That means that when you retrieve your changes from the stash, you'll always get the most recent changes first. A "stash" is a collection of changes that you've not yet committed. They might just be "raw" working directory changes, or they might be staged changes. Both can be stashed. So, for example, you can:

 1. Make some changes to your working directory
 2. Stage those changes
 3. Make some more changes without staging them
 4. Stash all of that
When you do, the "stash entry" will contain both the staged and unstaged changes and both your working directory and index will be reverted to the state of the last commit. It's a very convenient way to "pause" your work and come back to it later.

## Multiple Stashes
You can stash changes with a message. I rarely use a stash message personally because I rarely have more than one stash entry. I imagine if you keep a crazy deep stash then messages are useful, but I find that I usually stash, and then just a few minutes or hours later, I pop it back out. That said, here's the syntax to provide a message:
```
git stash -m "jdsl v0 almost working"
```

## Apply Without Removing from Stash
This will apply the most recent stash changes, just like `pop`, but it will keep the stash in the `stash list`:
```
git stash apply
```

## Remove a Stash Without Applying
This will remove the most recent stash from the `stash list` without applying it to your working directory:
```
git stash drop
```

## Reference a Specific Stash
Most stash commands allow you to reference a specific stash by its index. E.g.:
```
# Apply the third (0, 1, 2) most recent stash
git stash apply stash@{2}

# Remove the third most recent stash
git stash drop stash@{2}
```

# Revert
Where `git reset` is a sledgehammer, `git revert` [https://git-scm.com/docs/git-revert] is a scalpel. 
A revert is effectively an *anti* commit. It does not *remove* the commit (like reset), but instead creates a new commit that does the **exact opposite** of the commit being reverted. It undoes the change but keeps a full history of the change and its undoing.

## Using Revert
To revert a commit, you need to know the commit hash of the commit you want to revert. You can find this hash using `git log`. Once you have the hash, you can revert the commit using `git revert`:
```
git revert <commit-hash>
```

# Diff
The `git diff` [command ](https://git-scm.com/docs/git-diff) shows you the differences between... stuff. Differences between commits, the working tree, etc.
I frequently use it to look at the changes between the current state of my code and the last commit. For example:
```
# show the changes between the working tree and the last commit
git diff

# show the differences between the previous commit and the current state, including the last commit and uncommitted changes
git diff HEAD~1

# show the change between two commits
git diff COMMIT_HASH_1 COMMIT_HASH_2
```

# Revert vs. Reset

 - `git reset --soft`: Undo *commits* but keep changes staged
 - `git reset --hard`: Undo *commits* and discard changes
 - `git revert: Create a *new commit* that undoes a previous commit

## When to Reset
If you're working on your own branch, and you're just undoing something you've already committed, say you're cleaning everything up so you can open a pull request, then `git reset` is probably what you want.

When to Revert
However, if you want to undo a change that's already on a shared branch (especially if it's an older change), then `git revert` is the safer option. It won't rewrite any history, and therefore won't step on your coworkers' toes.

# Cherry Pick
There comes a time in every developer's life when you want to yoink a commit from a branch, but you don't want to merge or rebase because you don't want all the commits.
The `git cherry-pick` [command ](https://git-scm.com/docs/git-cherry-pick) solves this: 
```
git cherry-pick <commit-hash>
```

# Bisect

So we know how to fix problems in our code. We can either:
 - Revert the commit with the bug (this is more common on large teams)
 - "Fail forward" by just writing a new commit that fixes the bug (this is more common on small teams)

But there's another question: How do we find out when a bug was introduced?
That's where the `git bisect` [command ](https://git-scm.com/docs/git-bisect) comes in. Instead of manually checking all the commits (O(n) for Big O nerds), `git bisect` allows us to do a binary search (O(log n) for Big O nerds) to find the commit that introduced the bug.

Note:
`git bisect` isn't just for bugs, it can be used to find the commit that introduced any change, but issues like bugs and performance regressions are a common use case.

## How to Bisect
There are effectively 7 steps to bisecting:

 1. Start the bisect with `git bisect start`
 2. Select a "good" commit with `git bisect good <commitish>` (a commit where you're sure the bug wasn't present)
 3. Select a bad commit via `git bisect bad <commitish>` (a commit where you're sure the bug was present)
 4. Git will checkout a commit between the good and bad commits for you to test to see if the bug is present
 5. Execute `git bisect good` or `git bisect bad` to say the current commit is good or bad
 6. Loop back to step 4 (until `git bisect` completes)
 7. Exit the bisect mode with `git bisect reset`

When `git bisect` completes, it should give you the hash of the commit that introduced  the bug. 
Note:
Use the `git show HASH` [command ](https://git-scm.com/docs/git-show) to see what the commit introduced
If you're interested, the `git blame` [command ](https://git-scm.com/docs/git-blame) can be used to see who made the change, not just when it was made.

## Automating checking

From `man git-bisect`:
```
   Bisect run
       If you have a script that can tell if the current source code is good or bad, you can bisect by issuing the command:

           $ git bisect run my_script arguments

       Note that the script (my_script in the above example) should exit with code 0 if the
       current source code is good/old, and exit with a code between 1 and 127 (inclusive),
       except 125, if the current source code is bad/new.
```

# Worktrees
We've been saying "worktree" all throughout this course but I've been misusing it... I am sorry :( I've been saying "worktree" when I meant "main worktree", which is more precise because you can have more than one working tree.

## What Is a Worktree?
A `worktree` (or "working tree" or "working directory") is just the directory on your filesystem where the code you're tracking with Git lives. Usually, it's just the root of your Git repo (where the `.git` directory is). It contains:

 - Tracked files (files that Git knows about)
 - Untracked files (files that Git doesn't know about)
 - Modified files (files that Git knows about that have been changed since the last commit)

## The Worktree Command
Git has the `git worktree` [command ](https://git-scm.com/docs/git-worktree) that allows us to work with worktrees. The first subcommand we'll worry about is simple:
```
git worktree list
```
It lists all the worktrees you created.

# Linked Worktrees
We've talked about:

 - Stash (temporary storage for changes)
 - Branches (parallel lines of development)
 - Clone (copying an entire repo)

Worktrees accomplish a similar goal (allow you to work on different changes without losing work), but are particularly useful when:

 - You want to switch back and forth between the two change sets without having to run a bunch of `git` commands (not branches or stash)
 - You want to keep a light footprint on your machine that's still connected to the main repo (not clone)

## The Main Worktree
 - Contains the `.git` directory with the entire state of the repo
 - It is heavy (lots of data in there!). To get a new main working tree requires a `git clone` or `git init`

## A Linked Worktree
 - Contains a `.git` *file with a path to* the `main` working tree
 - It is light (essentially no data in there!), about as light as a branch
 - Can be complicated to work with when it comes to env files and secrets

## Create a Linked Worktree
To create a new worktree at a given [path ](https://git-scm.com/docs/git-worktree#Documentation/git-worktree.txt-addltpathgtltcommit-ishgt):
```
git worktree add <path> [<branch>]
```
Note:
Adding `<branch>` is optional. It will use the last part of the path as the branch name.

# No Duplicate Branches
Linked worktrees behave just like a "normal" `git` repo. You can create new branches, switch branches, delete branches, create tags, etc etc.

**BUT** there is one thing you **cannot** do... you cannot work on a branch that is currently checked out by any other working tree (main or linked).

## Tracking
So how does your `main` worktree know about your linked worktree? Well, the references are stored in the `.git/worktrees` directory!

## Upstream
When you make a change in a linked worktree, that change is automatically reflected in the main worktree!

It makes sense: the linked worktree doesn't have a .git directory, so it's not a separate repository. It's just a different view of the same repository.

You can almost think of a linked worktree as just another branch in the same repo, but with its own space on the filesystem.

## Delete Worktrees
You may never need to stash again! Okay, stash is still useful for tiny stuff, but worktrees are so much better for long-lived changes. However, at some point you will need to clean up your worktrees. The simplest way is the `remove` [subcommand ](https://git-scm.com/docs/git-worktree#Documentation/git-worktree.txt-remove):
```
git worktree remove WORKTREE_NAME
```
Note: When removing a worktree the asociated branch is not deleted, only the worktree directory.

An alternative is to delete the directory manually, then `prune` [https://git-scm.com/docs/git-worktree#Documentation/git-worktree.txt-prune] all the worktrees (removing the references to deleted directories):
```
git worktree prune
```

# Tags
We're going to wrap this course up on an easy one: `tags` [https://git-scm.com/book/en/v2/Git-Basics-Tagging]. A `tag` is a name linked to a commit that doesn't move between commits, unlike a branch. Tags can be created and deleted, but not modified.

## How to Tag
To list all current tags:
```
git tag
```
To create a tag on the current commit:
```
git tag -a "tag name" -m "tag message"
```
Note: Commits can have multiple tags

# Semver
"Semver" [https://semver.org/], or "Semantic Versioning", is a naming convention for versioning software. You've probably seen it around, it looks like this:

		v3.14.5 [major][minor][patch]
		
Note: The "v" isn't technically part of "semver", but it's often there to say "this is a version".

It has two primary purposes:
 - To give us a standard convention for versioning software
 - To help us understand the impact of a version change and if it's safe (how hard it will be) to upgrade to

Each part is a number that starts at 0 and increments upward forever. The rules are simple:

 - `MAJOR` increments when we make "breaking" changes (this is typically a big release, for example, Python 2 -> Python 3)
 - `MINOR` increments when we add new features in a backward-compatible manner
 - `PATCH` increments when we make backward-compatible bug fixes

To sort them from highest to lowest, you first compare the major versions, then the minor versions, and finally the patch versions. For example, a major version of `2` is always greater than a major version of `1`, regardless of the minor and patch versions.

*As a special case, major version `0` is typically considered to be pre-release software and thus the rules are more relaxed.*

# Conventional Tags
Tags are used for all sorts of reasons, but sometimes they're used to denote releases. In that case, tags that follow `semver` are common.
To tag:
```
git tag -a v3.10.2 -m "Fixed a lil bug"
```

Note:
Pretty much anywhere you can use a commit hash, you can use a tag name when working with the `git` CLI. A tag it's a "commitish".

Note:
*Optionally, you can push your tags up to your remote GitHub repo with* `git push origin --tags`.








































































































