# How to work in a team
This page will document our process when working on a task.

1. Pick up or create an issue card
2. In terminal cd into root folder make sure your master branch is up to date, run `git pull --rebase` the `--rebase` flag will make the git history more linear and will reduce the potential amount of merge conflicts. Learn more about it [here](https://git-scm.com/docs/git-rebase)
3. Checkout to a development branch by running the following git command in your terminal `git checkout -b "name-of-new-branch"` This will create and checkout to the new development branch
4. Push your branch to git by running `git push --set-upstream origin name-of-new-branch`
5. Now you're good to go, commit often!
6. Once you finish your task, create a merge request through gitlab :) 


# Tools you should set up
- linters (eslint for JavaScript, autopep8 for python)
- linter integration with your code editor

# Coding styles
- Follow established style guides when possible. [python](https://www.python.org/dev/peps/pep-0008/) [js-airbnb](https://github.com/airbnb/javascript)
- Be consistent with your naming conventions. Use full names when possible. For example, use `nextEventLocation` not, `nextEventLoc`

## JavaScript
- Name files `this-is-a-js-file.js`.
- Name variables, `camelCase`, constants `ALL_CAPS`. When declaring a variable, use `const`, unless you know for sure this variable will change in the future. 
- Prefer object destructuring

## Python 
- Name files `this_is_a_py_file.py`

## Accessibility concerns
- Images should be `<img scr="" alt="a smiling cat"/>`. It is redundant to say "picture for a smiling cat". 
- Buttons should always have a role, i.e `role="button"` or `role="submit"`
- Look it up if you are not sure about how to implement things

## Other things
- Delete unused files/code!!!!!!! If the code is not being used right now, delete them. Don't let "I might need it in the future" stop you from deleting them. If you need them later, just look it up on git
- Extra code → please no copying/pasting. If you are doing this, that means this piece of code should be extracted. Look into `react-frontend/src/lib/ulti.js`. 

