in this ICP we are implementing autoencoder

youtube link: https://youtu.be/9Uo7xOoaLIU

for the first question I added one more layer to the encoder and decoder and I also added encoder and decoder model. The encoder and decoder model will be used to encode and decode images. After that autoencoder model will be created which will be taken the input size which 784 and decoded layer. The decoded layer will also be using the encoded layer. 

Code:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP13/screenshots/1code.jpg)

For the second question we need to test the model on test data. After fitting the model The model and testing it on subset of test data The output wasn't that good due the low accuracy of model

The output:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP13/screenshots/1output.jpg)

After that we needed to plot the accuracy and loss of the model. the loss didn't decrease that much and accuracy was very low.

Plot:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP13/screenshots/1.5output.jpg)

Next, we needed to perform the same step on the denoisy data. for that we didnt need to add more layer. I added the encoder and decoder models for the test. and after the model was fitted I a tested the data on subset of ni0sy test data. The output wasn't that good due the low accuracy of model

code:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP13/screenshots/2code.jpg)
![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP13/screenshots/2.5code.jpg)

output, the model didn't do a good job in decoding the images:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP13/screenshots/2output.jpg)

then I plotted the accuracy and loss. the loss didn't decrease that much and accuracy was very low.

plot:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP13/screenshots/2.5output.jpg)
