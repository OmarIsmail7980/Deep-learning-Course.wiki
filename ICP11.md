In this ICP we will be creating our first CNN model

at first we will run the default source code

code:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP11/Screenshots/1code.jpg)


the accuracy that it is giving us is about 70%. we will try to add on to our model by adding more layers

code with new layers:

https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP11/Screenshots/1.5code.jpg

After adding the layers the model is giving us an accuracy of 

output after adding the layers:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP11/Screenshots/1.5output.jpg)


Next we will try to make prediction on the first 4 images. I ran a for loop to iterate through the array and perform predication on each image.

code for prediction on 4 images:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP11/Screenshots/2code.jpg)

on the output I was planning on plotting the images but it didn't show up.
output of the predictions:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP11/Screenshots/2output.jpg)


lastly, we will visualize loss and accuracy of the the entire model using matplotlib and history object.

code for the visualizations:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP11/Screenshots/3code.jpg)

training loss and accuracy and  was better after each epoch while validation was little bit higher, but that it expected since it is estimation of test error.

plots of accuracy and loss:

![](https://github.com/OmarIsmail7980/Deep-learning-Course/blob/main/ICP11/Screenshots/3output.jpg)