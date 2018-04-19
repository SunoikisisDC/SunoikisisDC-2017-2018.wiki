# Sunoikisis Digital Classics Spring/Summer 2018

## Session 2. The Classical Language Toolkit (CLTK)

**Thursday April 19, 2018, 17h00-18h15 CEST**

**Convenors**: Patrick J. Burns (New York University, Institute for the Study of the Ancient World)

**YouTube link**: https://www.youtube.com/watch?v=ADFt6yWgEKI

**Slides**: http://bit.ly/sunoikisisdc-2018-cltk-slides

**Notebook**: https://mybinder.org/v2/gh/diyclassics/sunoikisisdc-cltk/master?filepath=cltk-pipeline.ipynb

### Description

The [Classical Language Toolkit](http://cltk.org/) (CLTK) is a free and open-source [Python](https://www.python.org/) package that offers text analysis and natural language processing (NLP) support for the languages of Ancient, Classical, and Medieval Eurasia. Language-specific tokenizers, lemmatizers, POS-taggers, morphological parsers, etc. are available, under development, or in the feature-request list for several historical languages; Latin and Greek functionality are currently most complete.

In this SunoikisisDC session, I will use the CLTK to demonstrate a typical NLP pipeline for Latin:

1. Getting texts
2. Preprocessing
3. Tokenizing into sentences and words
4. Lemmatizing
5. POS-Tagging
6. Creating & visualizing frequency distributions

This pipeline will be presented in a series of interactive [Jupyter Notebooks](http://jupyter.org/) through [Binder](https://mybinder.org/) (Link will be available on Fri. Apr. 13). 

By way of conclusion, I will give an overview of the [CLTK’s contributor guidelines](https://github.com/cltk/cltk/wiki/Quickstart-for-contributors) and workflows using GitHub. The project is under active development and there are many opportunities for students in classical languages and related fields to contribute new tools (or improve existing ones!) for Latin and Greek, but even more so for the CLTK’s ever growing list of supported languages.

### Seminar readings

* Bird, S., E. Klein, and E. Loper. 2014. *Natural Language Processing with Python: Analyzing Text with the Natural Language Toolkit*. Sebastopol, CA. [Preface](http://www.nltk.org/book/ch00.html) and [Chapter 1](https://www.nltk.org/book/ch01.html). [NB: You can skim the code-heavy sections of Ch. 1—I will cover Python basics in the session. Still, it would be a good idea to have seen what the working code looks like and, most importantly, to get a sense of what is possible with the text processing in Python.]
* Walsh, B. and S. Horowitz. 2017. *Introduction to Text Analysis: A Coursebook*. [https://legacy.gitbook.com/book/bmw9t/introduction-to-text-analysis/details](https://legacy.gitbook.com/book/bmw9t/introduction-to-text-analysis/details). Specifically, [Why Read with a Computer](https://bmw9t.gitbooks.io/introduction-to-text-analysis/content/issues/why-read-with-a-computer.html), [Close Reading and Sources](https://bmw9t.gitbooks.io/introduction-to-text-analysis/content/close-reading/close-reading.html), and [How Computers Read Texts](https://bmw9t.gitbooks.io/introduction-to-text-analysis/content/cyborg-readers/computer-reading.html).
* Underwood, T. 2015. "Seven ways humanists are using computers to understand text." *The Stone and the Shell* blog, [https://tedunderwood.com/2015/06/04/seven-ways-humanists-are-using-computers-to-understand-text/](https://tedunderwood.com/2015/06/04/seven-ways-humanists-are-using-computers-to-understand-text/)

### Links and other resources

* [CLTK Installation](http://docs.cltk.org/en/latest/installation.html). [NB: You will not be required to install CLTK to participate during the session.]
* [CLTK Docs](http://docs.cltk.org/en/latest/index.html)
* DIYClassics ["Getting Started with Python/CLTK for Historical Languages"](https://diyclassics.github.io/getting-started-with-cltk/)
* ["Q&A with Kyle P. Johnson and Luke Hollis of the Classical Language Toolkit"](https://kleos.chs.harvard.edu/?p=5836) in *Kleos@CHS:The official news bulletin of the Center for Hellenic Studies*.

### Exercises

* Pick a text of your own from the Latin Library and take it through the same text analysis pipeline. Take note of any "errors" or irregularities in the results, e.g. an incorrect lemmatization or a dubious POS tag. Also describe how the frequency distribution for your text compares to my example from Cicero—do the same words appear in the top 10? top 25? Does the curve in the frequency plot look the same? NB: If you do not work in Latin, you can try a text in any language supported by CLTK. If you go this route, it would be particularly interesting to document difficulties, dead ends, and again "errors" or irregularities that you notice. Any questions about the process can be added to the GitHub "Issues" page for this presentation: https://github.com/diyclassics/sunoikisisdc-cltk/issues.
* If you are interested in more resources for working with CLTK, see the [CLTK Beginners' Exercises](https://github.com/cltk/cltk/wiki/Beginners%27-exercises). [NB: This is meant primarily for interested students looking for next steps with CLTK after the session.]
