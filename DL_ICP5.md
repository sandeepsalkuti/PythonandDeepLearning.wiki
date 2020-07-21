**DL_ICP5**

**In this ICP we have dealt with types of ANN and recurrent neural network along with use case of sentimental analysis on twitter dataset.**

***

**Problem-1.Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)**

**Solution:**

In this initially all required libraries are imported from keras then dataset is read as it contains unnecessary columns keeping only required columns and performing pre-processing on required columns like converting all data to lower and neglecting all except a-zA-Z0-9 using regular expression. from iterating over data replacing retweets with empty space. Then vectorizing data and creating our network using embedding layer and LSTM layer. Using Label encoder and converting to categorical values now fitting data to model and checking **accuracy score which is 0.68** and saving our model. Below is the working code snapshots.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP5/screenshots/4.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP5/screenshots/5.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP5/screenshots/6.JPG)


For this task I am again reloading the model and passing sentence to predict whether it is positive or negative or neutral statement. Below is the working code and output screenshot which states it is positive statement.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP5/screenshots/7.JPG)


***

**Problem2.Apply GridSearchCV on the source code provided in the class**

**Solution:**

For this task used same code as earlier task-1 by giving batch size and epochs with some values and applying GridSearchCV which is model hyperparameter optimization technique as well as using KerasClassifier class and fitting our data on the model and calculating accuracy score and displaying the accuracy, batch size  and epochs used.
Below is the working code and output screenshot.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP5/screenshots/8.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP5/screenshots/9.JPG)

**Best score is 0.683093 using {'batch_size': 20, 'epochs': 2}**

***

**Problem-3: Apply the code on spam data set available in the source code (text classification on the spam.csv data set)**

**Solution:**

This task is similar to task-1 but used spam dataset and checked accuracy score which is 0.98 below is the screenshot of working code and output.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP5/screenshots/10.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP5/screenshots/11.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP5/screenshots/12.JPG)


Additionally plotted loss and accuracy scalar plots in the tensor board below are the images from tensorboard.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP5/screenshots/1.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP5/screenshots/2.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP5/screenshots/3.JPG)


