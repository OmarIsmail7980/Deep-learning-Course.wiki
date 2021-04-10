On the first problem we needed to find an error inside the code. The error I found which was giving me an error was there was no input_dim specified in the input layer. I used .shape function which allowed to use the number of predictors to determine the number of features or the input dimension. after I did that the code ran fine. The final validation accuracy I achieved was 50%

code:


code output

Next I tried to place embedding layer and see if that will improve the accuracy. after I placed the embedding layer and flattened it I recieved a validation accuracy of 50%. which was the something. The embedding layer didn't improve the deep learning model at all.

code:


code output:


Next I performed the same steps using 20 news groups dataset. first I had to load the data, then I assigned the a variable the feature inside laoded 20 new group which is called Data. and target as the y variable. for the vocab_size I made it 1000 and I implemented it using a embedding layer. The validation accuracy I recieved was 81% which is pretty good.

code:


output:




