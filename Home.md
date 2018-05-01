
Read me:
Team member: 
                        Willson Wang
                        Shuyu Qin
                        Haoming Xu

                                           milestone1

What we did: Using the data of people survival or dead from Titanic sank to find the relationship between peoples’ background (such as age ,gender , ticket class and so on) and his or her survival possibilities.

Method: We use peoples’  ticket class, sex, age, number of siblings , number of parents or children and passenger fare through logistic regression and perceptron learning  to get the weight vector , then use cross validation to compare these two method which is better for training the data.
 
How to run: we have generated four code program: crossvalidation.m   class_error.m   logistic_reg.m   and   perceptron_learning.m
We just need to put the data matrix in crossvalidation() function, then we can get two errors from logistic regression and perceptron learning.
We can see that :  n=10, max iteration=10000, eta=0.01,
logerr =0.3028
pererr =0.2423

When we change the max iteration to 100000
logerr = 0.2465
pererr = 0.2507
  
When we change the max iteration to 200000
logerr =0.2437
pererr =0.2479

When we change the max iteration to 300000
logerr =0.2437
pererr = 0.2423

So the accuracy for the linear classifier is about 0.757, when the iteration get higher, the perceptron learning
is more precise than logistic learning.

                                         milestone2

method: We use gaussian process classifier to predict the people's survival probabilities and we have tried two different type kernels to see which one is better.

how to run: We have generated a python program gpc.py. It includes Marten kernel prediction, RBF kernel prediction
and cross-validation. We mainly use the sklearn.gaussian_process.kernels package to call the gaussian process classifier.
 
When we have run the program, we can see that the accuracy for the Marten kernel is about 0.742, the accuracy for
the RBF kernel is about 0.815.

                                         milestone3

method: We use dimensionality reduction to predict people's survival or dead. Particularly, we use the PCA method to decrease 6 dimension to 2 dimension. From sklearn.decomposition package we import PCA. Then we import the titanic sank data and training the data using PCA. The code has been supplied in the milestone3 package dimensionality.py.

how to run: We have generated a python program dimensionality.py. In this code, we put the 6 dimension data into 2 dimension. When we run the code, we can visualize the data, from the graph, the mean of data is 0. We still choose 10 fold cross-validation to test the precision of the data. We still use the Marten kernel prediction and RBF kernel prediction for the transformed data.

When we run the code, we can get that for the Marten kernel, the accuracy is about 0.687, the accuracy for the RBF kernel is about 0.696. The accuracy of the RBF kernel is a little higher than the Marten kernel, this is same as the milestone2. Compared with the milestone2, we can find that the accuracy for the data transformed by the dimensionality reduction is little lower than the primary data. We thought that this is caused by the reduction
of the dimension.                          
  
                                        Neural Network

method: We use neural network to train the data, from sklearn.neural_network package import MLPClassifier, then we still use cross-validation to test the accuracy of the neural network. Through the testing, we found that when the number of hidden layer is two, accuracy will be the highest. And when the number of units of each layer is 4, the accuracy will get highest. When the number of hidden layer more than 2 or the number of units more than 4, it will 
both cause the overfitting. So, finally we choose 4 units of each layer and 2 hidden layers as parameters.   

how to run: We have generated a python program neural network.py, it includes the neural network training and cross-validaton, we just need to run it.

When we run the code ,we can see that the accuracy of neural network is about 0.803. It's higher than the gaussian process, logistic learning and perceptron learning.


                                       Efficiency

Based on the running time of different training method, we can get the result that the logistic method is best for the titanic sank data, it takes the shortest running time and the accuracy is acceptable. (higher than marten kernel and dimensional reduction, almost equal to perceptron learning, lower than RBF kernel and neural network). We thought that this might caused by the size of the training data is not big enough. We only need to training for about 700 data points. If the size of data gets larger, maybe the neural network will be the better choice. Because neural network has the highest accuracy among all the methods(almost equal to RBF kernel, but RBF kernel takes much more time than neural network), and the running time of it just little longer than logistic learning.

Running time of each method using 10 folder cross-validation(in seconds):
logistic learning : 0.1369  
perceptron learning : 0.2206  
gaussian process marten kernel : 11.1339  
gaussian process Rbf kernel : 8.2746  
dimensionality reduction gaussian process marten kernel : 3.9404
dimensionality reduction gaussian process Rbf kernel : 1.3050 
neural network : 0.7887

                 
Milestone #4

When doing machine learning on a typical dataset. We need to analyze the nature of the dataset in order to choose the best model for the training. Alternatively, we might consider using multiple training methods (on part of the dataset if too many data) and figure out which one is the best.
Generally, if our model is pretty much linear, we can use perceptron for regression and logistic for classification (logistic provides us the bonus of getting probability of classification). When the dataset is small/medium, we might want to use Gaussian Processes to capture the non-linearity natures of the data. We can also do a dimensionality reduction in combination with other methods to take advantage of data compression, de-noising, decorrelation, and visualization. For a larger dataset, we can consider use neuro-network, given time and resources permit. It typically gives us a fairly good prediction although it can be quite hard to interpret meanings of different layers (with graphic data as a gorgeous exception sometimes).

(See part of the data in Milestone #1, #2, #3)  


 