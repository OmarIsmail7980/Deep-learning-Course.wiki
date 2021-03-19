In this ICP we worked on the MNIST dataset. the dataset has a collection of hand written number which will be used to train the model so it can classify a hand written number.

On the first question, after the model was trained I examined the validation accuracy and the trained accuracy then I also analyzed the loss for training and validation. both findings were created as plots. The training accuracy is higher than the validation and the training loss is lower than validation.

Code it will print two plots one for loss and one for accuracy:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP9/screenshot/1code.jpg)

accuracy plot:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP9/screenshot/1result.png)

Loss plot:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP9/screenshot/2result.png)

For the second question, the model will be asked to classify a random image. The number I picked was 4 and the model classified it accurately.

Code:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP9/screenshot/2code.jpg)

Image Plot:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP9/screenshot/4plot.png)

Prediction: 

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP9/screenshot/4results2.jpg)


The third Question, I added 2 additional layers with tanh and sigmoid activation function. After training model on there wasn't an observable change on the result of the model.

Code:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP9/screenshot/3code.jpg)

Before adding more hidden layers:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP9/screenshot/relu%20result.jpg)

After adding the layers:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP9/screenshot/tanh%20and%20sigmoid%20result.jpg)

For the last part, I tried training model on non standardized data then check the result. There was about about 1% decrease in the validation. 

Code, the standardized code has been commented out:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP9/screenshot/4code.jpg)


Result with non standardized data:
![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP9/screenshot/4results.jpg)