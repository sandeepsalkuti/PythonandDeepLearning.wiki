**DL_ICP6**

**In this class we have dealt with Autoencoders in unsupervised learning,Types of regularized autoencoders, Different kinds of noises etc. along with use case on Simple autoencoder-Reconstructing the existing image, which will contain most important features of the image using fashion_MNIST dataset and Stacked autoencoder which is Denoising autoencoder.**

***

**Problem-1:Add one more hidden layer to autoencoder**

**Solution:**
In this task to the existing Autoencoded network we added hidden layers at both encoded and decoded layer. By doing so we can see a minute change in loss and accuracy. In this all required libraries are imported as well as input layer is encoded and reconstruction of it is done knowingly decoded layer and model is created by mapping input to reconstructed layer. Data preparation is done and fitting our data on model created. Below is the working code and output screenshot of layers adding adding to network.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP6/screenshots/1.JPG)

***

**Problem-2:Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib**

**Solution:**
 In this task additional to complete model created in task-1 visualizing one of test image and making our model to predict the image and plotting the predicted image. As we can see both images are plotted before and after prediction of test images in below screenshots.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP6/screenshots/2.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP6/screenshots/3.JPG)

***

**Problem-3: Repeat the question 2 on the denoisening autoencoder**

**SOlution:**
In this task we are adding noise to our MNIST Dataset by sampling random values from Gaussian distribution by using np.random.normal() and adding it to our original images to change pixel values. Then fitting our model on this noisy data and plotting images of original noisy data and predicted data.Below is the working code of adding noise.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP6/screenshots/4.JPG)

Below are the plot after adding noise in the data.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP6/screenshots/5.JPG)

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP6/screenshots/6.JPG)


***

**Problem-4:plot loss and accuracy using the history object**

**Solution:**
In this task we are plotting loss by using history object and below is the working code and plot.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP6/screenshots/7.JPG)

***

**Bonus: Visualize the compressed version of the input data in the middle layer**

**Solution:**
In this task we need to plot compressed image of input data and below is the image covering original images, noised images,encoded images and reconstructed images.

![](https://github.com/sandeepsalkuti/PythonandDeepLearning/blob/master/DL_ICP6/screenshots/8.JPG)

