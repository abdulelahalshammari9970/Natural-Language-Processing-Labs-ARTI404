# Lab 13 – Information Retrieval for RAG


## Overview

This lab introduces Information Retrieval (IR), which finds the most relevant documents in a collection
for a user query. IR is the first step of Retrieval-Augmented Generation (RAG), where the retrieved documents
are later passed to a language model as supporting context. The lab is divided into two parts.

**Part 1 – Information Retrieval for RAG:** A small collection of NLP course notes is converted into TF-IDF vectors
(sparse retrieval). The query is converted with the same vectorizer, cosine similarity is calculated between the query
and every document, and the top-k most relevant documents are returned. In the exercises, a search function is used
to find the notes about named entity recognition (Exercise 1), and the query "document representation" is searched
with k=1 and k=3 to see how changing k affects the results, and why TF-IDF misses documents when the words do not
match exactly (Exercise 2).

**Part 2 – Search Functions and Retrieval Approaches:** The retrieval steps are combined into a reusable `search()`
function, and sparse retrieval (TF-IDF) is compared with dense retrieval (learned embeddings). It also shows that a
high rank does not always mean a good match, and improves the search by skipping documents with a score of zero.
In the practice questions, the search function is used to find the note about named entity recognition (Question 1),
and a new document about BERT is added to the collection and the TF-IDF vectors are rebuilt, with an explanation of
why rebuilding is necessary (Question 2).


## Requirements

- Python 3
- scikit-learn
- Jupyter Notebook / Google Colab
