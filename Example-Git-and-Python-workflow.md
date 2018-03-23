1. [Fork CLTK on GitHub](https://github.com/cltk/cltk/fork)
1. Clone the forked repo (`$ git clone https://github.com/<your_username>/cltk.git`)
1. `$ cd cltk`
1. Add the source CLTK as an "upstream" remote (`git remote add upstream https://github.com/cltk/cltk.git`)
1. `$ python3.6 -m venv venv`  # 'venv' in .gitignore so won't get uploaded
1. `$ source venv/bin/activate`
1. `$ python setup.py install`
1. `$ pip3 install ipython`  # optional but helpful for development
1. `$ git branch feature-fix`  # make your own branch
1. `$ git checkout feature-fix`
1. write code and make commits as usual
1. `$ git checkout master`
1. `$ git merge feature-fix`
1. `$ python setup.py install`  # this will overwrite your old version in the virtual env
1. run tests for modules you changed
1. If tests are good, then checkout master (`git checkout master`)
1. Get any updates from the upstream: `git pull upstream master`
1. `$ git push origin master` (remember, this is to your fork)
1. Through GitHub, make pull request (<https://github.com/<your_username\>/cltk/pull/new/master>)
1. Once PR is made, the Travis CI build server checks all tests and Codecov runs a report on test coverage. The reports are available in the PR page and also emailed to admins.
1. From there, an admin accepts or reject the PR

# Tentatitive: Branch-based Git Workflow
Branch-based workflow that supports teams and projects where deployments are made regularly. 
This guide explains how and why GitHub Flow works.
## Steps
1. [Fork CLTK on GitHub](https://github.com/cltk/cltk/fork)
1. Clone the forked repo (`$ git clone https://github.com/<your_username>/cltk.git`)
1. `$ cd cltk`
1. Add the source CLTK as an "upstream" remote (`git remote add upstream https://github.com/cltk/cltk.git`)
1. `$ python3.6 -m venv venv`  # 'venv' in .gitignore so won't get uploaded
1. `$ source venv/bin/activate`
1. `$ python setup.py install`
1. `$ pip3 install ipython`  # optional but helpful for development
1. Get any updates from the upstream: `git pull upstream master` before creating any branch
2. Update your fork `git push -f origin master`
1. From your master run `$ git checkout -b feature-branch/fix-branch`  # make your own branch
1. Write code and make commits as usual (never commit directly in your master), Keep it in your mind never use `git add .` to avoid to add unneeded files
1. Run tests for modules you changed from your feature/fix branch
1. Get any updates from the upstream: `git pull upstream master` into your current feature/fix branch 
1. If tests are good, then push your changes to your origin `git push [origin] [feature/fix branch]`, (remember, this is to your fork)
1. Through GitHub, make pull request from your remote `feature/fix branch`
1. Once a Pull Request has been opened, the person or team reviewing your changes may have questions or comments, the Travis CI build server checks all tests and Codecov runs a report on test coverage. The reports are available in the PR page and also emailed to admins.
1. From there, an admin accepts or reject the PR

For more information read  [Github Branch-based workflow](https://guides.github.com/introduction/flow/)