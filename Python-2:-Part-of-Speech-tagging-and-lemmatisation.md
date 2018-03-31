# Sunoikisis Digital Classics Spring/Summer 2018

## Session 9. Python 2: Part of Speech tagging and lemmatisation

**Thursday March 22, 2018, 16h00-17h15 Greenwich Mean Time**

**Convenors**: Barbara McGillivray (The Alan Turing Institute / University of Cambridge), Matteo Romanello (École polytechnique fédérale de Lausanne)

**YouTube link**: https://www.youtube.com/watch?v=Vj_klkncihg&feature=youtu.be

**Slides**: https://drive.google.com/open?id=1fV_kFqZCdMyGVVqFnuT_y2umTlfp2wiC

[**Jupyter notebook**](https://github.com/SunoikisisDC/SunoikisisDC-2017-2018/blob/master/Spring%202018%20-%20Slides%20and%20Materials/Session_9_PoSTagging_Lemmatization.ipynb)
### Description

This lecture gives an introduction to two types of morphological annotation: **Part of Speech tagging** and **lemmatisation**, for both Ancient Greek and Latin texts. 

For each type of annotations we will: 1) explain the theory bit behind it; 2) give an overview of the applicable methods, as well as existing challenges; 3) give hands-on examples of how to perform that type of annotations automatically (in Python).

Familiarity with the Python programming language as well as with regular expressions is assumed. 
The hands-on examples will mostly rely on the [Classical Language Toolkit](https://github.com/cltk), and will be made available as a runnable Jupyter notebook.

### Outline

- General introduction
- Part of Speech tagging: theory, methods and challenges
- Part of Speech tagging of Greek and Latin texts in Python
- Lemmatisation: theory, methods and challenges
- Lemmatisation of Greek and Latin texts in Python

### Required readings

* Helmut Schmid (1994). Probabilistic Part-of-Speech Tagging Using Decision Trees. _Proceedings of International Conference on New Methods in Language Processing, Manchester, UK_. Available: [http://www.cis.uni-muenchen.de/~schmid/tools/TreeTagger/data/tree-tagger1.pdf](http://www.cis.uni-muenchen.de/~schmid/tools/TreeTagger/data/tree-tagger1.pdf)

### Other resources

* Barbara McGillivray (2014). _Methods in Latin Computational Linguistics_. Leiden: Brill (Chapters 1 and 2), available for the students of this course [here](https://drive.google.com/file/d/0BzocAohSpt3-RHJ4d3BJSzAtMlE/view?usp=sharing) (**NB** not Open Access)

### Exercise

- install Jupyter and all necessary libraries using [these instructions](https://github.com/SunoikisisDC/SunoikisisDC-2017-2018/blob/master/Spring%202018%20-%20Slides%20and%20Materials/Session_9_PoSTagging_Lemmatization/INSTALL.md)
- prepare a corpus of Ancient Greek (by re-running code above)
    - use Perseus data
    - convert the data (TEI/XML + Betacode => Plain Text + UTF-8)
    - create a `PlaintextCorpusReader`
- pick a specific work in the corpus (e.g. one you are particularly familiar with)
- lemmatize using CLTK (see documentation for Greek lemmatization)
- and finally... spot the lemmatization errors!