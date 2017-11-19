In class assignment - 5

![](https://github.com/sindhumudireddy16/Python/blob/master/ICP5%20DL/Documents/WhatsApp%20Image%202017-11-18%20at%2010.53.11%20PM.jpeg)

![](https://github.com/sindhumudireddy16/Python/blob/master/ICP5%20DL/Documents/WhatsApp%20Image%202017-11-18%20at%2010.53.02%20PM.jpeg)

![](https://github.com/sindhumudireddy16/Python/blob/master/ICP5%20DL/Documents/WhatsApp%20Image%202017-11-18%20at%2010.52.46%20PM.jpeg)

![](https://github.com/sindhumudireddy16/Python/blob/master/ICP5%20DL/Documents/WhatsApp%20Image%202017-11-18%20at%2010.52.25%20PM.jpeg)

**outputs for accuracy and loss after optimizer is changed**

![](https://github.com/sindhumudireddy16/Python/blob/master/ICP5%20DL/Documents/WhatsApp%20Image%202017-11-18%20at%2010.48.40%20PM.jpeg)

![](https://github.com/sindhumudireddy16/Python/blob/master/ICP5%20DL/Documents/WhatsApp%20Image%202017-11-18%20at%2010.48.40%20PM(1).jpeg)

**Summary of program:**
For Summary of whole output we have defined file and summary writers on loss and accuracy.
Here we have changed single layer LSTM to 2-layer LSTM by adding a command line: ' rnn_cell = rnn.MultiRNNCell([rnn.BasicLSTMCell(n_hidden),rnn.BasicLSTMCell(n_hidden)])'

In a single layer RNN, the output is produced by passing it through a single hidden state which fails to capture hierarchical (think temporal) structure of a sequence. With a multi-layered RNN, such structure is captured which results in better performance.


