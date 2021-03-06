In this ICP we explored preprocessing with nltk

for the first question, we needed to change the classieifer to SVM set the  tfidf vectorizer parameter to TfidfVectorizer(ngram_range=(1,2)) and end stop_words = 'english' then see how accuracy changes. at first the model was using MultnomialNB and the accuracy was 70%. After changing into svm and did the above changes the accuracy was 81%

the second question asked to do preprocessing on wiki page:

Tokenization
Pos
Stemming
Lemmantization
Trigram
NER

Source code for 1
Source code for 2