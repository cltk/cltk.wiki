The core CLTK project is intended to be relatively easy to extend. In most cases, following the examples of what has been done for Greek or Latin will be sufficient guide.

# Fork and clone source
* Fork the CLTK in GitHub ([directions](https://guides.github.com/activities/forking/#fork)).
* Clone your newly cloned repository ([directions](https://guides.github.com/activities/forking/#clone)).

# Add a corpus
The following directions show how to add a corpus for, for example, Hebrew.
* Within your local CLTK directory, make the directory `cltk/corpus/hebrew`.
* Make the empty file `cltk/corpus/hebrew/__init__.py`.
* Make the file `cltk/corpus/hebrew/corpora.py`.
* In `corpora.py`, follow the examples at, e.g., `cltk/corpus/greek/corpora.py`. The format is a Python list of dictionaries, one for each corpus. For example, here is the dictionary entry for one particular Greek corpus:
``` python
    {'encoding': 'utf-8',
     'homepage': 'https://github.com/cltk/greek_corpus_perseus',
     'markup': 'tei_xml',
     'name': 'greek_text_perseus',
     'location': 'remote',
     'type': 'text',
     'path': 'https://raw.githubusercontent.com/cltk/greek_corpus_perseus/master/greek_corpus_perseus_new.tar.gz'},
```
At a minimum, `name`, `location`, `type`, and `path` are required. (Note that I will cover what `path` should be in several steps below.)
* In the file `cltk/corpus/utils/importer.py`, add a Hebrew option to the methods `_check_corpus_availability()` and `list_corpora()`, and also to the variable `AVAILABLE_LANGUAGES`.
* Import the new Hebrew `corpora.py` into `importer.py`, at the top of the file: `from cltk.corpus.greek.corpora import HEBREW_CORPORA`.
* Create a new repository on your own account for the new corpus ([directions](https://help.github.com/articles/create-a-repo/)). For examples of what these repositories can look like, see the various CLTK repositories at: https://github.com/cltk
* Once your corpus is now available on GitHub, you can make the `.tar.gz` file which CLTK users will use to download it. For example, if the corpus files are in a directory called `special_hebrew_corpus`, you would create the tar with the command: `cd special_hebrew_corpus && tar -zcvf ../special_hebrew_corpus.tar.gz * && cd ..`. This ensures that the compressed folder will expand all of its files into its current directory.
* To find the download `path` for `corpora.py`, add your username and repository name to this URL: 'https://raw.githubusercontent.com/<YOUR_GITHUB_USERNAME>/<YOUR_CORPUS_REPOSITORY_NAME>/master/special_hebrew_corpus.tar.gz'
* To test your work: from within your CLTK repository, make and activate a new virtual environment. Then
``` shell
pip install cltk
pip uninstall -y cltk
python setup.py sdist install
```
and then enter a Python shell and attempt to download your new corpus to `~cltk_data/` ([directions on importing corpora](http://docs.cltk.org/en/latest/importing_corpora.html)).
* If you are happy with what you have done, make a pull request to the CLTK to accept you new code ([directions](https://guides.github.com/activities/forking/#making-a-pull-request)) and, preferably, transfer ownership of the repository to the `cltk` group ([directions](https://help.github.com/articles/transferring-a-repository/)).