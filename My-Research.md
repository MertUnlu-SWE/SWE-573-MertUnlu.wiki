## Git: My Understanding and Notes

## What is Git?
After watchhing some videos and doing research, I studied Git as a version control system. It’s a tool that helps you keep track of changes in your code. This way if you mess up or want to try something new, you can always go back to a previous version.

## How Git Works Basically
Git works by taking snapshots of the code whenever you save your changes which are called commits. It’s kind of like a timeline where each commit represents a checkpoint. If you want to see what your project looks like at a specific time, you can travel to that commit.

## My Notes on Git Workflow

Creating a Repository (git init)
A repository is a folder that stores your project along with all its history.
If I am starting from scratch, I can use "git init" to create a new repo in my project folder.
If I want to work on an existing project, I can use "git clone (repository_link)" to copy someone else's repo to my local machine.

Staging Changes (git add)
Before actually saving my changes, I need to stage them.
"git add (filename)" or "git add ." (to add all changes) marks the files that I want to include in the next commit.

Committing (git commit)
"git commit -m 'message describing what changed'" saves the staged changes to the repository with given message.

Pushing to a Remote Repository (git push)
After committing locally, I use "git push" to send my changes to a remote repository such as GitHub.

Pulling Changes (git pull)
When working with others, I use "git pull" to fetch the latest changes from the remote repo and update my local copy.

Branching (git branch and git checkout -b)
Branching allows me to work on a new feature without affecting the main code.
I create a new branch using "git branch (branch_name)" and switch to it using "git checkout (branch_name)" or "git checkout -b (branch_name)" to do both.

Merging (git merge)
Once I’m okay with my new feature, I can merge it back into the main branch using "git checkout main" and then "git merge (branch_name)".
Sometimes, conflicts happen when two branches change the same lines of code. In that happens, I need to manually resolve them.

## How Merging Works
Merging is when I take the changes from one branch and integrate them into another. Git usually does this automatically, but sometimes if two people change the same file, it can result in a conflict. I then have to open the file, see both versions of the code and decide which version to keep.

## How Does it Work Behind the Scenes?
There are some basics of the workflow of using git and github:

Working Directory:
This is my current project folder where I’m making changes. Git tracks these files but doesn’t save anything until I add and commit them.

Staging Area:
When I use git add, the changes go into a temporary place called the staging area. It a preview of what I’m about to commit.

Local Repository:
Once I commit, Git saves the changes in my local repository which is stored on my computer.

Remote Repository:
If I push my changes, Git sends them to a remote server like GitHub. This is useful for sharing my work with others on a project.

## Why Use Git

Version History:
I can go back to any previous version of my project. If I make a mistake, I don’t lose my progress.

Branching and Experimentation:
I can try out new features without affecting the main project. If I like the changes, I can merge them back. If not, I can discard them.

Collaboration:
Git makes it easy to work on a project with multiple people. Everyone can work on different parts without messing up each other’s code.

## Wikidata: Examination

## What is Wikidata?
After doing some research and experimenting, I learned that Wikidata is a free and open knowledge base that stores structured data. It’s similar to a database where different kinds of information are linked together. Wikidata focuses on connecting pieces of data and makes it easier to find related information. Using the API, you can search for items, retrieve details, or even make changes. It's similar to a tool that helps you ask questions to the database and get the information in a structured format such as JSON. I tried a few simple tests to understand how it works.

## Retrieving Data With ID
Each data in wikidata has a unique id which can be given to find the desired one. Below I did an example of finding "Michael Schumacher" using id
https://www.wikidata.org/w/api.php?action=wbgetentities&ids=Q9671&format=json
