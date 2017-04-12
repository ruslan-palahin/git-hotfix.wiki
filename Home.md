## 1. Install.
Simply copy repository and add symbolic link to bin-path (described on main readme).

## 2. Config.
You can write `hf config` in project root directory if you want to change defaults:

`hf config` 

## 3. New branch.
For example there is a task in your tracking system "#1234 Add form validation". Lest start working on it!

`hf 1234`

This will create new branch from master. Let's write some code...

## 4. Commit changes.
When you want to finish you task (or logical step in your task) do it simply with:

`hf save`

If you want to add comment:

`hf save "validation for name field"`

"save" command will also push you branch into remote "origin" to share your work with teammates or let you continue work from home at any moment.

## 5. Finishing task.
To save merge changes into master run:

`hf save master`

And if you want to add comment to commit:

`hf save master "validation for name field"`

And if you want to merge into 2 (or more) branches (where "develop production qa" existing branch names):

`hf save develop production qa "validation for name field"`

## 6. Deploy
Replace "save" to "deploy" if you want to run deploy tasks after merging to source branch:

`hf deploy master "validation for name field"`

You can describe deploy tasks in .hf.yml after `hf config` running.


