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
    {'name': 'greek_text_perseus',
     'location': 'remote',
     'type': 'text'},
```
* In the file `cltk/corpus/utils/importer.py`, add a Hebrew option to the methods `_check_corpus_availability()` and `list_corpora()`, and also to the variable `AVAILABLE_LANGUAGES`.
* Import the new Hebrew `corpora.py` into `importer.py`, at the top of the file: `from cltk.corpus.greek.corpora import HEBREW_CORPORA`.
* Create a new repository on your own account for the new corpus ([directions](https://help.github.com/articles/create-a-repo/)). For examples of what these repositories can look like, see the various CLTK repositories at: https://github.com/cltk
* To test your work: from within your CLTK repository, make and activate a new virtual environment. Then:
``` shell
pip install cltk
pip uninstall -y cltk
python setup.py install
```
Next enter a Python shell (e.g., `$ python` and attempt to import your new corpus to `~cltk_data/` ([docs on importing corpora](http://docs.cltk.org/en/latest/importing_corpora.html)).
* If you are happy with what you have done, (a) make a pull request to the CLTK to accept you new code ([directions](https://guides.github.com/activities/forking/#making-a-pull-request)) and (b) transfer ownership of the corpus repository to the `cltk` group ([directions](https://help.github.com/articles/transferring-a-repository/)). (If ownership cannot be transferred, then open a ticket on the [CLTK Issues tracker](https://github.com/cltk/cltk/issues) requesting that your corpus be forked.)