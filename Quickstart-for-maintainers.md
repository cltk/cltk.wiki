# How to release software

These instructions are only intended for the few people who have the responsibility of packaging and uploading new versions of the CLTK, for users' installation via the `pip` program.

## Gaining push access to PyPI

PyPI is the website used by most open source Python projects. It is a repository which allows users to search for and download source code.

1. [Register as new user](https://pypi.python.org/pypi?:action=register_form)
1. Confirm your identity with the confirmation email sent
1. Contact one of the CLTK PyPI Owners with your username. This Owner will add you as an Owner or Maintainer to the CLTK project on PyPI.

## Using `distutils`

`distutils` is an old, idiosyncratic package that is required to package Python. Don't invest time into learning more about it, unless you absolutely must.

1. On your local computer, make a `.pypirc` file in your home dir that looks like this ([more about it here](https://docs.python.org/3.5/distutils/packageindex.html#the-pypirc-file)):
    ``` python
    [distutils]
    index-servers =
        pypi
    
    [pypi]
    username: <username>
    password: <password>
    ```
1. [Check that the latest build on master is passing](https://travis-ci.org/cltk/cltk/branches).
1. Make sure that you are working off the CLTK master repo (<https://github.com/cltk/cltk>) and not your own personal. This is important, lest you accidentally package your fork (including the gremlins that tend to occasionally sneak into all of our local copies).
1. Make sure you are on the master branch (`git branch -a`), that you don't have any un-commited code (`git status`), and that you have pulled the most recent remote (`git pull origin master`).
1. If everything is up to date, then you are ready to bump the release version in `setup.py`, under `version=`. We follow the principles of [semantic versioning](http://semver.org/), which  means that the first digit (major) we rarely change (only for major backwards-compatibility breaking changes), the second (minor) we change seldom, and the final (patch) increment frequently. In most cases, you'll just bump the patch, say `0.1.43.0` to `0.1.44`. Once this is done, remember to commit this new version (e.g., `git commit -am 'bump version to 0.1.44'`).
1. Update the contributors file: `python cltk/utils/contributors.py`.
1. Now, build the code one more time, just to be sure everything works: `python setup.py sdist build`.
1. Finally, you are ready to upload with: `python setup.py sdist upload`. This builds a source tarball and uploads it. You'll get a 200 code returned if the post to PyPI was successful. ([More docs here on uploading to PyPI](https://docs.python.org/3.5/distutils/packageindex.html#the-upload-command).)

## Update the DOI

Finally, we need to release a version on GitHub, which triggers the creation of a new, unique DOI.

1. Go to <https://github.com/cltk/cltk/releases/new>. For "Tag version" and "Releast title" give the version number with a "v" in front (e.g., `v0.1.44`). For release notes, say what's new. To get an idea of the commits that have been made since the last release, you can find the date of the previous release on [cltk/cltk/releases](https://github.com/cltk/cltk/releases) and then see closed PRs at [cltk/cltk/pulls](https://github.com/cltk/cltk/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aclosed). This will tell you what has been added to master since the last upload to PyPI. Finally, click the green "Publish release" button.
1. Look [here for the latest version on Zenodo](https://zenodo.org/search?ln=en&p=cltk&action_search=). See the DOI badge on the right side of the page, click on it, and record the last digit of the URL (http://dx.doi.org/10.5281/zenodo.**59248**. This is the DOI for the version (while the first digits (`10.5281`) are unique to the CLTK project). If after 10 minutes the latest release does not appear, contact Kyle Johnson.
1. Update the `README.md` with the latest DOI release (in two places, both in the badge).