This page contains a technical report about correlated topic models including a brief explanation of used techniques and a tutorial for using tools generated. This is part of the course CSC495 – Undergraduate Research, from the Computer Science Department at SUNY Plattsburgh.

Advisor: Dr. Steven P. Crain  
Student: Leonardo Alves Miguel

## 1. Introduction

Text Mining is a relatively recent science. Before the advent of computer and machines with high-processing power, it was difficult even to gather a considerable amount of information together what would take a great amount of time, space, and money. The evolution of our processing machines and the internet later created a completely new phenomenon resulting from the great amount of data generated and the need of techniques for exploiting it was evident. Then, Data Mining, as well as Text Mining, was born.

In 1958, Lisowsky catalogued all terms in Hebrew scriptures including all different contexts where the words appeared. With that, he could find out important semantic information about the texts. A more simplified representation of a set of documents consists of Bags of Words (BOWs). This is simply a bidimensional matrix counting the number of occurrence of each term in each document. The problem with both representations is the high dimensionality.

The problem with high dimensionality is that it is difficult and costly to deal with it. Ideally, we would like to reduce the space without losing information, but when the order of the words were lost by using BOWs or Lisowsky method, some information was also lost. It is a principle of dimension reduction that it is impossible to do it and keep absolutely all information.

Once we cannot have a perfect readable representation of a set of documents because it would take a great amount of space and would be too complex for our understanding, we will focus on getting the main ideas of the dataset. Main ideas can be expressed with just a few meaningful words. With this small space in hands, we can gather substantial information about large datasets. They are also very handleable offering a good environment for testing new approaches.

Topic modelling is a way of associating documents with ideas, represented as latent topics. Each document is associated to each topic with different weights. This technique combines clustering and dimension reduction, offering a way of turning a huge dataset in a manageable space.

The output of topic modelling algorithms can be handled in several ways. In the algorithm used in this work, there are three simple ways of analyzing the reduced data: using the relation between word and topics, using the relation between documents and topics, and using the relation between topics and themselves. A plausible way of dealing with it is turning the output into a graph that ideally represents the connection between ideas in the dataset.

Finally, we reach the goal of this work. We want a way of analyzing how ideas flow through the topics. Spreading activation is an idea from Psychology that tries to explain how our brain works, moving through a network of ideas to retrieve an information. A possible hypothesis of how to use it together with topic modelling is applying the derived spreading activation algorithm to some sort of graph, and look at how information flows to it in different ways.

## 2. Preparing Data
### 2.1 Removing Trash

Before thinking about how to process a dataset, we need to make sure that it is processable. The techniques used in this work expect to deal just with words, although they tolerate some other uses do not expect to use it with an exaggeratedly noisy dataset. Actually, noise like headers, footers, tags, and other structures with a high frequency in the dataset can be disastrous to the process. Therefore, an obvious task before applying them is to remove all punctuation, blank lines, possible trash, non-meaningful documents, and non-meaningful words.
For removing all trash from the documents, there is an R package called tm (which stands for Text Mining package) that have some very useful functions described below (reference):

• removeNumber: Remove numbers from a text document – all digits from 0 to 9.  
• removePunctuation: Remove punctuation from a text document – all the following symbols !"#$%&'()*+, \-./:;<=>?@ []^_`{|}~  
• removeWords: Remove given words from a text document.  
• stripWhitespace: Strip extra whitespace from a text document. Multiple whitespace characters are collapsed to a single blank.  
• stemDocument: Stem words in a text document using Porter’s stemming algorithm – keep just the stem of each word, for example, the word “waited” would become “wait” (reference).

The tm package also has some useful features, like the stopwords function. Stop words are words that have a high frequency in a language but does not add significant semantical meaning to a sentence. These words are used in a sentence to keep its structure and the understanding of a text and can appear several times in the same phrase. The process of removing stop words vary according to the purpose of the processing that follows it and usually are removed before processing because it could generate noise or distort the algorithms behavior. This package contains the following stop words in this function:

