# Working on this app locally and pushing up to Github

## First, if you haven't cloned down the repo for direct working, go to the repo and press 'clone or download'.

Copy the clone url. In your command line, run this command `git clone ` followed by the copied clone url.

## Second, work on your own branch.

This ensures that working code will not be broken if anything goes wrong in personal development.
To create your new branch, run this command while in the project file: `git checkout -b your_new_branch_name_here`
To check which branch you are currently on, simply run `git branch`

NEVER WORK DIRECTLY ON THE MASTER BRANCH!!!!!

## Third, adding commiting and pushing your changes to the repo

When ACP-ing new content to the repo, first run `git status` to see the files you've changed.
If you want to all add all the changes you've made, run `git add .`
If you want to add one file or multiple select files, run `git add specific_file_path other_file_path`

To commit (save), run `git commit -m "some message about what you've changed"`

To push, run `git push origin whichever_branch_you're_on`
