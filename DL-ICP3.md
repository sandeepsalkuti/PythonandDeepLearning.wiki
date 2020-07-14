**DL-ICP3**

**In this ICP we have dealt with different topics like Bag of words model,Word embedding, Types of word embeddings, Skip gram model, Overfitting and underfitting in machine learning etc.**

***

**Problem-1.In the code provided,there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run**

**Solution:**

Three main problems identified while executing code are:

1.Input dimension values is not given as we have 2000 numbered words I have given input_dim value as 2000.

2.From the dataset as there are three values in the target column so output neurons should  be three.

3.I have changed activation function from 'sigmoid' to 'softmax' as it is multi class classification problem softmax works better and yields better results.
Upon updating above three problems code works fine and working code is attached below.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP3/screenshots/task1-1.JPG)


Output results are attached below.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP3/screenshots/task1-2.JPG)

***

**Problem-2.Add embedding layer to the model, did you experience any improvement?**

**Solution:**

In this task everything is similar to task one before here we tokenize the data and get vocabulary words from that then applying pad_sequences to ensure all sequence has same length. Then added embedding layer before adding dense layer to network and checked for accuracy score how they have changed. Below is working code snapshot.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP3/screenshots/task2-1.JPG)

Below is snapshot for output samples **where loss and accuracy values are decreased compared with before adding embedded layer.**

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP3/screenshots/task2-2.JPG)

***

**Problem-3.Apply the code on 20_newsgroup data set we worked in the previous classes**

**Solution:**

Here I changed dataset to fetch_20newsgroups and applied same code as task-2. Then checked for accuracy changes happened. Below is the screenshot of working code.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP3/screenshots/task3-1.JPG)

Below is screenshot for output sample.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP3/screenshots/task3-2.JPG)

***

**Bonus question**
**1.Plot the loss and accuracy using history object**
**2.Predict over one sample of data and check what will be the prediction for that**

**Solution:**

In this task plotted loss and accuracy using history object and checked predicted value. Performed this on word embedded program and below are plots and predicted value.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP3/screenshots/task4.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP3/screenshots/task4-1.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP3/screenshots/task4-2.JPG)

 Performed this on fetch_20newsgroups program and below are plots and predicted value.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP3/screenshots/task4-3.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL-ICP3/screenshots/task4-4.JPG)