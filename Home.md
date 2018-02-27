
Read me:
Team member: 
                        Willson Wang
                        Shuyu Qin
                        Haoming Xu

What we did: Using the data of people survival or dead from Titanic sank to find the relationship         between peoples’ background (such as age ,gender , ticket class and so on) and his or her survival possibilities.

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

