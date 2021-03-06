In this ICP we explored preprocessing with nltk

for the first question, we needed to change the classieifer to SVM set the  tfidf vectorizer parameter to TfidfVectorizer(ngram_range=(1,2)) and end stop_words = 'english' then see how accuracy changes. at first the model was using MultnomialNB and the accuracy was 70%. After changing into svm and did the above changes the accuracy was 81%

Results:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP7/Screenshots/1.aResult.jpg)

the second question asked to do preprocessing on wiki page, screenshots are only a subset of the output since the output was big:

Tokenization

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP7/Screenshots/tokenizing.jpg)


Pos

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP7/Screenshots/pos.jpg)


Stemming

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP7/Screenshots/stemming.jpg)


Lemmantization

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP7/Screenshots/lementazation.jpg)

Trigram

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP7/Screenshots/trigram.jpg)


NER

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP7/Screenshots/NER.jpg)

Source code for 1

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP7/Screenshots/1code.jpg)

Source code for 2

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP7/Screenshots/2code1.jpg)
![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP7/Screenshots/2code2.jpg)

video: https://youtu.be/RuksKR2WU20