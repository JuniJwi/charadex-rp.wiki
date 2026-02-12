# I. Version Control

> [!IMPORTANT]
> This article briefly explains what **Version Control** is.
> 
> If you already know about version control, you can move on to [Hosting](https://github.com/JuniJwi/charadex-rp/wiki/Hosting).

Version control is a safety measure used for large, lengthy projects (especially coding projects with multiple collaborators).

It allows you to save a history of every single save or "version" of a large project. Think of this as file recovery for an art file.

Before getting started, I would highly recommend downloading [Github Desktop](https://desktop.github.com/download/) as a means of managing your repository on your computer. *You guys have it so good. Back in my day we had to use Sourcetree or the console and--*

## Branches

First, there are different versions of your project called branches. Think of them as alternate universes for your project. The `main` branch is the 'canon' branch. It is considered the official, stable version of your code.

If you wanted to test to see what your site looks like with all the links turned red, you can make a branch called `red-links` where all the links are changed to red. Then you can switch between `main` and `red-links` at your leisure while you decide which you like better. If you decide to canonize `red-links`, you "merge" it into `main` to apply it to the canon.

You should probably be making a branch each time you start development. Then, when you've reached a good stopping point or completed the changes, merge it into main and delete the branch.

## Commits

Every time you save a file in a github project, the changes are added to a list of changes to be grouped into a "commit". Once you name this commit and assign it to a branch, the whole collection of changes made are saved in that branch's current state. A commit is sort of like a super-save. The names are usually indicative of the change that commit represents.

It is strongly recommended to make commits frequently.

## Repository

It is important to note that the files exist in 2-3 places:

1. On your computer, called "**local**".
1. In your github repository, called "**repo**".
1. On your server, called "**production**" or prod.

Sometimes, the repo and prod are functionally the same place (in the case of github pages).

Whenever you make changes on "local", even if you commit them, they still need to be "pushed". This means your computer is uploading those changes to the repo.

Likewise, whenever the repo is updated, you also need to "pull" to download any changes to your computer.

The reason push/pull exists is because multiple people may work on the same files.

## Conflict Resolution

One of the whole points of version control is to resolve conflicts (like paradoxes).

For example, if you changed all the links red, and your friend changed all the links blue, instead of overwriting changes immediately, github will ask you to "resolve" the conflict by telling it which changes are appropriate to keep and which ones should be discarded. It saves this in a commit so that it maintains a record of history for this decision.

Basically, using Version Control turns all of you into time travelers and you have to duke it out to establish the canon timeline.

# II. Order of Operations

These are the basic steps for your workflow:

## Update Local

1. Switch to the `main` branch of your repository.
1. `pull` (or `fetch origin`) to make sure your local files are up to date with the repo.

## Create a New Branch

This is **optional**. If you're making a tiny change, you can commit directly to `main`. But getting into the habit of using branches will make your life easier.

1. Create a new working branch with an easily identifiable name for the changes you're about to make.
  - For example, if I wanted to go the extra mile and make a branch for my config changes, I might name it `config`.
1. Be sure you switch to the branch before starting your work.
1. You can publish your branch to put it in the repo.

It is highly recommended that if you are working with collaborators, you always make a branch for your changes.

## Make your Changes

1. Before you make ANY changes, always PULL!
  - This may be redundant now, but if you are collaborating on the same branch as someone else (or god forbid you are both changing `main` at the same time), you will create conflicts by ignoring this step.
1. Make changes to your files and save them.
1. As you do this, you should see Github Desktop start to collect your changes in a list. You can compare the old and new code.
1. Name your commit as a summary of your changes, and commit them to your branch.
  - You should see the changes disappear from the changes tab, and appear instead in history.
1. Once you push (or publish, if you haven't yet), the commit will be uploaded to the repo.

Repeat this step as many times as you need.

# Merge Your Changes

Only needed if you are working from a branch!

1. Create a `pull request`. You can do this through Github Desktop or github in the browser.
  - It will ask you to merge *from* a branch *to* a branch. Select `main` as the branch you're merging into.
  - While you can merge without a pull request, a PR is recommended because it lets you preview changes.
1. Github will compare for any conflicts. Wait for it to finish.
  1. If there are conflicts, resolve them! You can...
    1. Delete code that shouldn't be there
    1. Preserve code that should be there
    1. Keep both sets of changes, if needed
  1. Delete the "brackets" that Github puts around conflicts.
1. Complete and merge in the pull request, this will create a commit.
1. Now it is safe to delete the branch. The changes should be in `main`.

Here is an example of a conflict:
```
This is sample text.
<<<<<<< HEAD
The "HEAD" section is the current change (on main in this case).
=======
The section below the ='s is the incoming change text.
>>>>>>> branch-name
Code text continues down here.
```
Note that the incoming change is not always the one you want to keep. Sometimes, you may even want to keep both sections of code.

> [!TIP]
> Visual Studio Code will automatically format github merge conflicts with a UI that allows you to select the option to choose one, the other, or both changes with just a click!

Resolving conflicts becomes easier with practice.

---

Presuming that you've committed your configuration changes and pushed them to your repository, you can head over to [Hosting](https://github.com/JuniJwi/charadex-rp/wiki/Hosting) to figure out where to put your site in a place that others can access them.
