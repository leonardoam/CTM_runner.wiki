## 2.1 Removing Trash

Before thinking about how to process a dataset, we need to make sure that it is processable. The techniques used in this work expect to deal just with words, although they tolerate some other uses do not expect to use it with an exaggeratedly noisy dataset. Actually, noise like headers, footers, tags, and other structures with a high frequency in the dataset can be disastrous to the process. Therefore, an obvious task before applying them is to remove all punctuation, blank lines, possible trash, non-meaningful documents, and non-meaningful words.
For removing all trash from the documents, there is an R package called tm (which stands for Text Mining package) that have some very useful functions described below (reference):

• removeNumber: Remove numbers from a text document – all digits from 0 to 9.  
• removePunctuation: Remove punctuation from a text document – all the following symbols !"#$%&'()*+, \-./:;<=>?@ []^_`{|}~  
• removeWords: Remove given words from a text document.  
• stripWhitespace: Strip extra whitespace from a text document. Multiple whitespace characters are collapsed to a single blank.  
• stemDocument: Stem words in a text document using Porter’s stemming algorithm – keep just the stem of each word, for example, the word “waited” would become “wait” (reference).

The tm package also has some useful features, like the stopwords function. Stop words are words that have a high frequency in a language but does not add significant semantical meaning to a sentence. These words are used in a sentence to keep its structure and the understanding of a text and can appear several times in the same phrase. The process of removing stop words vary according to the purpose of the processing that follows it and usually are removed before processing because it could generate noise or distort the algorithms behavior. This package contains the following stop words in this function: