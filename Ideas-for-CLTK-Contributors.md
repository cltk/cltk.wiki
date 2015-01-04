CLTK contributors generally have some knowledge of at least one Classical language and also of the Python programming language. The following lists consist of project ideas for contributors who skew in one direction or the other.

Beyond these lists, you can also find project ideas on the [CLTK issue board](https://github.com/kylepjohnson/cltk/issues).

### More natural language, less Python
* Take a lead linguistic role for language! See the [[list of Classical languages]] for more.
* Improve the [Betacode translator for Ancient Greek](https://github.com/kylepjohnson/cltk/blob/master/cltk/corpus/classical_greek/beta_to_unicode.py). See notes in the file for more.
* Help to improve the processing of the [TLG and PHI corpus importers](https://github.com/kylepjohnson/cltk/blob/master/cltk/corpus/common/compiler.py). We need to be able to properly mark up and filter out data from these files before writing them into the `~/cltk_data/compiled/` directory.
* Add a corpus to the CLTK group ([directions](https://github.com/kylepjohnson/cltk/wiki/How-to-add-language-support-to-the-CLTK)).
* Edit computer-generated part-of-speech files ([about and directions](http://kyle-p-johnson.com/blog/2014/11/07/human-editable-POS-tagged-text.html)).

### Less natural language, more Python
* Take a lead programming role for a language! See the [[list of Classical languages]] for more.
* Help to parse the index files that come with the TLG and PHI corpora. When the TLG compiler is run, the JSON file `index_author_works.txt` is created. This needs to be improved by adding the extra data which comes in the TLG's indices for genre, dates, gender, and geographical location. For help parsing the indices, inspect the [source to Diogenes](http://sourceforge.net/projects/diogenes/files/diogenes/3.1.6/).
* Add a corpus to the CLTK group ([directions](https://github.com/kylepjohnson/cltk/wiki/How-to-add-language-support-to-the-CLTK)).