Python is known for its clean style and readable syntax: "Simple is better than complex" ([The Zen of Python](https://www.python.org/dev/peps/pep-0020/)). With its goal of lowering the bar to NLP for Classical languages, the CLTK looks to these precepts as guiding principles.

What follow are practical, somewhat opinionated guidelines for contributors, should one have any uncertainty while contributing to the CLTK. For basic info about contributing, see the [Quickstart for contributors](https://github.com/cltk/cltk/wiki/Quickstart-for-contributors). For a detailed example of a Python/Git/GitHub workflow, see [Example Git and Python workflow](https://github.com/cltk/cltk/wiki/Example-Git-and-Python-workflow).

## Style
* [Keep it simple](https://en.wikipedia.org/wiki/KISS_principle)! The CLTK's code base needs to be welcoming to outsiders, in order that as many contributors as possible can contribute. We cannot presume that language experts are also professional programmers. If an intermediate Pythonist cannot immediately grok what a piece of code is supposed to do, please consider refactoring.
* Refer to [The Elements of Python Style](https://github.com/amontalenti/elements-of-python-style).
* Run [Pylint](https://www.pylint.org/) on all of the code you touch. We don't expect perfect scores, but hope for something above a 5.0/10.0. Install with `pip install pylint` and run with `$ pylint <path/to/your/module.py>`.
* We use [Quantified code](https://www.quantifiedcode.com/app/project/ac803b087b1543e190dc31224dd7f4bf) to report problems of style (and more serious issues, too).

## Testing
Code coverage is the percentage of code that is tested in a unit test. Unit tests are critical to a project like the CLTK, because there are a sizable number of contributors, which means increased opportunities for accidentally breaking someone else's code.

* Basic rule for contributors: Write at least one test for every new function you create. See the [cltk/tests](https://github.com/cltk/cltk/tree/master/cltk/tests) directory for examples. Every top-level directory (`stem`, `stop`, etc.) has a module for their respective tests (`test_stem.py`, `test_stop.py`, etc.). Also remember that every unit test function name must start with `test_`.
* Test with [Nose](https://nose.readthedocs.org/en/latest/). Install with `pip install nose` and run with `$ nosetests`. This will produce statistics about what of your code needs tests written.
* We use two websites, [Codecov](https://codecov.io/github/cltk/cltk?branch=master) and [Coveralls](https://coveralls.io/github/kylepjohnson/cltk) which integrate with GitHub and report coverage statistics in an approachable way.
* [Travis CI](https://travis-ci.org/cltk/cltk) is a build server which automatically runs tests upon every commit to the CLTK. If you have branched the CLTK and plan on making multiple contributions, we recommend getting a free account and testing your branch on it. All tests must pass before any pull request is accepted.