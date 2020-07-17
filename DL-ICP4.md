**DL-ICP4**

**In this ICP we dealt with convolutional neural network(CNN), padding in CNN, Pooling layer and an use case of Image classification.**

***

**Problem1: Follow the instruction below and then report how the performance changed.(apply all at once)**

**•	Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.**

**•	Dropout layer at 20%.**

**•	Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.**

**•	Max Pool layer with size 2×2.**

**•	Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.**

**•	Dropout layer at 20%.**

**•	Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.**

**•	Max Pool layer with size 2×2.**

**•	Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function.**

**•	Dropout layer at 20%.**

**•	Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.**

**•	Max Pool layer with size 2×2.**

**•	Flatten layer.**

**•	Dropout layer at 20%.**

**•	Fully connected layer with 1024 units and a rectifier activation function.**

**•	Dropout layer at 20%.**

**•	Fully connected layer with 512 units and a rectifier activation function.**

**•	Dropout layer at 20%.**

**•	Fully connected output layer with 10 units and a Softmax activation function**


**Solution:**

In this task initially imported all required libraries from keras then loaded **cifar10** dataset which contains 60,000 different images where each image is of similar size like 32*32*3. Normalized the data and did one hot encoding to transform output variable into binary. Structuring using convolutional layers, drop out to ensure our model not falls in overfitting then followed by max pooling and at end flattening  network to fully connected network so we can make further predictions. Now compiling our model and fitting with data. Checking accuracy score and plotting loss & accuracy plots so we can compare scores after adding more layers. As per task now adding more layers accordingly and checking accuracy score we observe that score has been decreased from 59.57% to 51.34%. Below is screenshot of working code.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP4/Screenshots1/3.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP4/Screenshots1/4.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP4/Screenshots1/5.JPG)

Below is screenshot of output sample.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP4/Screenshots1/6.JPG)

**Problem-2: predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not**

**Solution:**

Before predicting images from test data I saved prepared model and loaded saved model and predicted images now. Below are predicted images and their actual labels so it confirms whether model has predicted correctly or not. Below is working code for prediction.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP4/Screenshots1/7.JPG)

Below is the output predicted test images.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP4/Screenshots1/8.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP4/Screenshots1/9.JPG)

***

**Problem-3: Visualize Loss and Accuracy using the history object**

**Solution:**

After building the model Visualized loss and accuracy using history object from the model. We can compare plots of loss and accuracy using history object before adding more layers and later. Below is working code for plot and plot diagrams.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP4/Screenshots1/11.JPG)

***

**Bonus Task**
**Program the question 2 using the saved model (.h5 model)**

Model has been saved into HDF5 file which contains models complete architecture, compile() info and weight values. Below is sample code attached.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP4/Screenshots1/10.JPG)

Below is how file has been save.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP4/Screenshots1/12.JPG)
