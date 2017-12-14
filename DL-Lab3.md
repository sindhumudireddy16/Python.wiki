                                                                                               Sindhu Mudireddy
                                                                                                         16242444
**Introduction**
Here our task is to determine and implement the text classification for neural networks they are CNN, RNN and LSTM. CNN can only perform on the input which is given at that instant. Whereas, the RNN can do the prediction based on the previous outputs. Therefore, for text classification RNN is better than CNN. There is a special type of RNN which is called as LSTM recurring neural network. Using the LSTM recurring neural network we can encode all the data which is occurred in the previous outputs before the feed forward networks is ran.
**Objective:**
The main objective of this assignment is to implement the CNN, RNN and LSTM recurring neural networks and compare the outputs of RNN and LSTM outputs by using the same datasets.
**Approaches/Methods**:
The most approaching method for text classification is considered unifying model. The model for text classification problem is language modelling problem. LSTM is a method to implement the text classification.
**Work flow:**
Importing the required packages.
Giving the data set as an input which is training for the model.
Determining the parameters and setting up the values for the parameters.
Defining the Number of units in RNN cell
Implementing the LSTM layers and RNN cell
Loss and Optimizer values
Model evaluation
Generating a minibatch, Add some randomness on selection process. 
Check for the output

**Dataset:**
Here we have used the dataset of English broadcast news speech. Here the speech files are given as an input or training to the model.

**Parameters:**
ABC Nightline
CNN Early edition
Loss value
Accuracy of prediction
Learning Rate
Evaluation and discussion:
CNN:
![](https://github.com/sindhumudireddy16/Python/blob/master/Deep%20Learning%20Lab%203/Document/CNN%20output.png)
 



RNN:
![](https://github.com/sindhumudireddy16/Python/blob/master/Deep%20Learning%20Lab%203/Document/RNN%20output.png)
 


LSTM:
![](https://github.com/sindhumudireddy16/Python/blob/master/Deep%20Learning%20Lab%203/Document/LSTM%20output.png)
 


Conclusion:
From these outputs we can say that LSTM has more prediction capacity than RNN. Hence the performance of LSTM is best among all approaches.
References:
https://www.quora.com/Which-Dataset-can-be-used-for-LSTM-Is-MNIST-dataset-allowed
http://deeplearning.net/datasets/






