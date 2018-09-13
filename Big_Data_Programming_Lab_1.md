# Lab_Assignment_1

## objective:

the objective in the first assignment of task 1 we need to find out the FACEBOOK mutual friends.
the input for this problem is:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_1/Documentation/q1.JPG)

## Algorithm used:
here we are using the Map reduce algorithm to calculate the mutual friends for all the users.

the working procedure for the Map reduce algorithm is shown below:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_1/Documentation/flow%20chart.jpg)


Here the mapper first calculated all the mutual friends list for all the friends as key-value pairs.After in the shuffling phase we got the result as mutual friends for all users by step wise. 

We can observe the shuffled output in the flowchart image.

After that the shuffled outputs are goes to the inputs for the reducer phase. In this phase the reducer produce the mutual friends between the two users, for example for A,B the Mutual friends are C,D. like that it gives the result of all the mutual friends between every two users.

the code for this algorithm is:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_1/Documentation/code%201_1.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_1/Documentation/code1_2.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_1/Documentation/code1_3.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_1/Documentation/code1_4.JPG)

after the running the code through the Eclipse in the cloudera, the console screen is:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_1/Documentation/console_1.JPG)

the input for this algorithm is:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_1/Documentation/input%20for%20common%20friend.JPG)

after processing all the steps involved we got the output as:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_1/Documentation/output%20for%20common%20friend.JPG)


## TASK -2:

In the second task we need to calculate the average for text with map reduce algorithm.

the code for this map reduce algorithm is:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_1/Documentation/code2_1.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_1/Documentation/code2_2.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_1/Documentation/code2_3.JPG)


the input for this algorithm is:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_1/Documentation/input_file_2_1.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_1/Documentation/input_file_2_2.JPG)

Actually here the mapper splits all the inputs from the two text files.The mapper produces the output as key value pairs.Here we created the combiner, it calculates the average for those values and reducer will gives the final result.

the output is:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_1/Documentation/output2.JPG) 

















