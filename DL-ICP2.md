**Deep Learning- ICP2**

In this chapter we dealt with different concepts related to neural networks like forward propagation, backward propagation, Gradient descent, Loss function, Activation function, callback etc.

***

**Problem-1.using the history object in the source code, plot the loss and accuracy for both training data and validation data.**

**Solution:**

In this task initially imported required libraries from keras then read dataset from mnist. Data is pre-processed like converting shape into single feature dimension which is later fed to neural network then splitted training data and testing data where data is scaled because as input image or text data contains values from 0-255. VAlues are converted to integers using one hot encoding process then created network with functional call of sequential method and adding hidden layers with some non linear activation methods to it. Compiled the model to produce neural network and fitted our training data and evaluated both test and train data.
For this task using history object plotted accuracy and loss of training and test data and shown the figures.Below is the working code images.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP2/screenshots/task1-4.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP2/screenshots/task1-5.JPG)

Below are screenshots of output code samples

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP2/screenshots/task1-1.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP2/screenshots/task1-2.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP2/screenshots/task1-3.JPG)

***
**Problem-2.plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image in the test data**

**Solution:**

In this task initially build of network and data processing is same as task-1, additionally plotted one image in the test data after data reading is done and at the end based on model created predicting our model on the one of image from test data and printing predicted value to screen. Below is the working code attached.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP2/screenshots/task2-3.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP2/screenshots/task2-4.JPG)

Below are screenshots of output code samples

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP2/screenshots/task2-1.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP2/screenshots/task2-2.JPG)

***

**Problem-3.We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens**

**Solution:**

Here in this task till building model is similar to task-1 but at the time of creating network compiling my model with different non linear activation functions like 'tanh', 'sigmoid' and checking how accuracy changes.**Accuracy value has been increased a bit and loss has been decreased on with adding these activation functions**. Below is the screenshot of working code.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP2/screenshots/task3-2.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP2/screenshots/task3-3.JPG)

Below are the screenshots of output code samples.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP2/screenshots/task3-1.JPG)

***

**Problem-4.Run the same code without scaling the images, how the accuracy changes?**

**Solution:**

Earlier in task-1 i have done scaling to both training and testing data so that it matches with input data format but in this task i removed scaling and applied raw data for the model and checked **accuracy it has been decreased from previous and loss has been increased without scaling**.Below is the screenshot of working code.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP2/screenshots/task4-2.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP2/screenshots/task4-3.JPG)

Below is the screenshot of output code.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP2/screenshots/task4-1.JPG)