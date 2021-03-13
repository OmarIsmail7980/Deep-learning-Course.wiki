## This ICP was about creating deep learning models

for the first question I was tasked to add more hidden layers to already created model. I added 2 hidden layers which use relu and sigmoid activation function. I also included He and Glorot weight initialization techniques so weights won't be identical and their is a good variance between them. After adding the additional hidden layers the accuracy jumped from 61% to 70%.

The code:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP8/Screenshots/1%20code.jpg)

result with summary:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP8/Screenshots/1%20result.jpg)

For the second question I implemented a deep neural network model for the breast cancer dataset. for data cleaning phase I dropped the id and unnamed: 32 features since they can't contribute to the model. I implemented 3 hidden layers with 30 input neurons and 20 neuron for each hidden layer. the hidden layers all used relu activation function and for the output layer I used single neuron with sigmoid as the activation function. after training model and testing it the model achieved an accuracy of 91%

The code:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP8/Screenshots/2code.jpg)

result with summary:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP8/Screenshots/2result.jpg)

for the last question we had to further improve the source code for the second question by standardizing the inputs. I used standard scaler to standardize all the inputs except for the dependent variable. The code is identical for the second plus the standardization phase. after running the code the model achieved 96% accuracy which shows how important standardizing data and get them in the same range is for deep learning.

The code:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP8/Screenshots/3code.jpg) 

result with summary:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP8/Screenshots/3result.jpg)


