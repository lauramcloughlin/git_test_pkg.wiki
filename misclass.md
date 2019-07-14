## misclass

### Importing
Import it into Python as follows:
```
from py_text_misclass import misclass

misclass(X, y, y_pred_label, word_count_matrix, tfidf_matrix, all_word_count_matrix, path)
```
### Arguments to pass to function

The data types of the argument to be passed to the misclass function along with a description of the data expected.
 
* X - pandas Series -  raw text to be classified.
* y - pandas Series -  class label values.
* y_pred_label - currently numpy array / pandas Series - predicted class label values.
* word_count_matrix - pandas DataFrame - dense version of term frequency matrix.
* tfidf_matrix - pandas DataFrame - dense version of tf-idf matrix.
* all_word_count_matrix - pandas DataFrame - dense version of term frequency matrix before processing, inclusive of all tokens.
* path - string - name of dataset, used a page title