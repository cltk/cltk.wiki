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