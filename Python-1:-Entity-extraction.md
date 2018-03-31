# Sunoikisis Digital Classics Spring/Summer 2018

## Session 8. Python 1: Entity extraction

**Thursday March 15, 2018, 16h00-17h15 Greenwich Mean Time**

**Convenors**: Francesco Mambrini (DAI, Berlin), Simona Stoyanova (Institute of Classical Studies)

**YouTube link**: https://youtu.be/99_TaiqIc2Q

**Jupyter notebooks**:
- [Introduction to Python](https://github.com/simonastoyanova/SunoikisisDC_Python/blob/master/SunoikisisPythonI.ipynb)
- [Practice texts and files used in teaching notebook](https://github.com/simonastoyanova/SunoikisisDC_Python)
- [Introduction to Named-Entity Recognition using Python](https://github.com/SunoikisisDC/SunoikisisDC-2017-2018/blob/master/Spring%202018%20-%20Slides%20and%20Materials/Session_8_Named%20Entity%20Extraction.ipynb)

### Description

This session will introduce the basic programming concepts and syntax of Python. We will demonstrate their application in named entity extraction from text (places, people etc.), also known as Named Entity Recognition (NER).

The class will be presented in an iPython notebook - a collection of code snippets and other resources (e.g. text, images, etc.) that are useful to understand what the code does (here an example). We will not be able to set up a notebook server, so participants will not be able to do hands-on exercises during the session. Instead, we ask participants to install [Jupyter](http://jupyter.org/install) and open the iPython notebook we will provide here.

#### Outline:
1. Overview of the class
2. Introduction to Python
3. Regular expressions
4. Introduction to Information Extraction and Named Entity Recognition (NER)
5. NER: definitions and tasks (extraction, classification, disambiguation); capitalised words

### Seminar readings

* Seth van Hooland, Max De Wilde, Ruben Verborgh, Thomas Steiner, Rik Van de Walle, 'Exploring entity recognition and disambiguation for cultural heritage collections', Literary and Linguistic Computing, Volume 30, Issue 2, 1 June 2015, Pages 262–279. Available at <http://freeyourmetadata.org/publications/named-entity-recognition.pdf>  
* M. Romanello (2016), “Exploring Citation Networks to Study Intertextuality in Classics” in Digital Humanities Quarterly, 2(1). Available at <http://www.digitalhumanities.org/dhq/vol/10/2/000255/000255.html> 
    
### Other resources

* C. Neudecker, Named entity recognition for digitised historical newspapers. Available at <http://blog.kbresearch.nl/2014/03/03/ner-newspapers/>
* S. Bird, E. Klein and E. Loper, *Natural Language Processing with Python*, O’Reilly, 2009. Available at: http://www.nltk.org/book/:
    - Ch. 1 “Language Processing and Python”: sections 1 & 2 ([link](http://www.nltk.org/book/ch01.html))
    - Ch. 7 “Extracting Information from Text”, sections 1 & 5 ([link](http://www.nltk.org/book/ch07.html)) 
* * Learn more Python with: [Codecademy](https://www.codecademy.com/en/tracks/python); [Python Programming for the Humanities](http://www.karsdorp.io/python-course/); [Programming Historian](https://programminghistorian.org/lessons/?topic=python); [Python for Everybody](https://www.py4e.com/).

### Essay title

tba

### Exercise

Following closely on the code discussed during the lecture, write a Python script that performs Named-Entity Recognition on a Latin text of your choice. Your script must implement a binary classification (`Entity, O`, where `O` means "not a named entity") and must execute the following tasks:
* Read a text of your choice from the Latin Library
* Apply our `baseline` classification of Entity (using the `istitle` string method)
* Apply the `CLTK` entity classifier
* print (or alternatively: write to an output file) the tokens + the two annotations in parallel; every line must have the structure: `token baseline_annotation cltk_annotation` 