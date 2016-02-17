Python is known for its standards-based style: "There should be one-- and preferably only one --obvious way to do it" ([The Zen of Python](https://www.python.org/dev/peps/pep-0020/)). With its goal of lowering the bar to NLP for Classical languages, the CLTK adheres to this principle whenever possible.

What follow are some practical, somewhat opinionated guidelines for contributors to go by, if one has any uncertainty in the process of contributing to the CLTK.

## Style
* [Keep it simple](https://en.wikipedia.org/wiki/KISS_principle)! The CLTK's code aims to be as transparent as possible, in order that as many contributors as possible can contribute. We cannot presume that language experts are also professional programmers. If a mid-level Pythonist cannot immediately see what a piece of code is supposed to do, it should be streamlined.
* Read [The Elements of Python Style](https://github.com/amontalenti/elements-of-python-style).
* Run [Pylint](https://www.pylint.org/) on all of the code you touch. We don't expect perfect scores, but hope for something above a 5.0/10.0. Install with `pip install pylint` and run with `$ pylint <path/to/your/module.py>`.
* We use [Quantified code](https://www.quantifiedcode.com/app/project/ac803b087b1543e190dc31224dd7f4bf) to report problems of style (and more serious issues, too).

## Testing
Code coverage is the percentage of code that is tested in a unit test. Unit tests are critical to a project like the CLTK, because there are a sizable number of contributors, which means more opportunities for accidentally breaking someone else's code.

* Basic rule for contributors: Write at least one test for every new function you create. See the [cltk/tests](https://github.com/cltk/cltk/tree/master/cltk/tests) directory for examples. Every top-level directory (`stem`, `stop`, etc.) have a module for their respective tests. Every unit test function name must start with `test_`.
* Test with [Nose](https://nose.readthedocs.org/en/latest/). Install with `pip install nose` and run with `$ nosetests`. This will produce statistics about what of your code needs tests written.
* We use two websites, [Codecov](https://codecov.io/github/cltk/cltk?branch=master) and [Coveralls](https://coveralls.io/github/kylepjohnson/cltk) which integrate with GitHub and report coverage statistics in an approachable way.
* [Travis CI](https://travis-ci.org/cltk/cltk) is a build server which automatically runs tests upon every commit to the CLTK. If you have branched the CLTK and plan on making contributions over a long period of time, we recommend getting a free account and testing your branch on it. All tests must pass before any pull request is accepted.