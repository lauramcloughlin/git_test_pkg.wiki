## user_input_misclass

### Importing
Import it into Python as follows:
```
from py_text_misclass import user_input_misclass

user_input_misclass.main()
```
### User input

To fulfill the user input a number of 
* Enter the relative path to data?

Enter the relative path to the data file as a text string
Data file expected as csv file, tab separated, containing two attributes, one attribute of text instances and one attribute of class labels.

* Remove Stopwords? 

Valid input: Y or N. If yes, then there is another prompt to specify the stop words to remove

* Stopwords, from Text File (F) or CountVectorizer (C) list? 

To use CountVectoizers built in stop word list - select C, or alternatively, to supply your own list of stop words to be removed - select F.
The list of stop words must be available in a text file called stopwords.txt and located within the same directory that the user_input_misclass function is called.

A sample list of stop words is available as a text file called stopwords.txt. The list of stop words is from CountVectorizers built-in list and can be used as a starting point for creating your own list of stop words to be removed.

Valid input: F or C. default value - C

* Stem(S), Lemmitisation(L), or None?

Valid input:  S, L or N. default value - N

* Enter number of n grams? 

Valid input: 1,2,3,4.  default value - 1

* Enter number of min df?

Valid input: in the range 1 - 10. default value - 1 

* Enter number of max df?

Valid input: in the range 0.5-1.0. default value - 1.0

* Select a classifier?

Valid input: LR, KNN, DT, NB or SVM. default value - NB