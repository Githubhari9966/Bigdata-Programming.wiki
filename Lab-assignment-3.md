# Big Data programming Lab Assignment 3

Name: Raji Trinadha Muppala

Githublink:https://github.com/rmuppala/BigdataProg/tree/master/Lab3

Name: Hari Naga Raju velivela


question1:

facebook mutual friends: in this we need to find out the mutual friends or items if we take friends as the input or the numbers as the input.

here we took the input for this question is: https://umkc.app.box.com/s/w3kjvikyxm7nerkp75sdnqfvnj7rhs50

here is the code and output screenshots are

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/facebook_friends_code.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/2.out.JPG)

question2:
in this we need to create the data frames by using the input csv files. here i am using the FIFA worldcup datasets as the input files.

here is the code:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/dataframe_code.JPG)

now we need to implement some queries on the given datasets. here are the queries we have developed.

https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/source/queries.txt

the results for the for the queries are:

1. here accessing the stadium column from dataframe1

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/1_q1.JPG)

2.using GroupBy by the city in Dataframe1

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/1_q2.JPG)

3. regester the data frame in the temporary view.

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/1_q3.1.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/1_q3.2.JPG)


4.global temperory view on the data frame:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/1_q4.JPG)

5. accessing the column year, country, goals scored from the WorldCups data with the condition where GoalsScored grater than 100.

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/1_q4.JPG)

6.pattern recognition:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/1_q6.1.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/1_q6.2.JPG)

7.finding the average goals scored by grouping home_team_name

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/1_q7.JPG)

8.accessing the columns Stage,Stadium,City,HomeTeam_Name from WorldCupMatches data where home team goals between 5 and 10.

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/1_q8.JPG)

9.getting the name of the home team name and it's maximum number of goals in the duration of 10 years from 2000 to 2010by grouping the home team name. 

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/1_q9.1.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/1_q9.2.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/1_q9.3.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/1_q9.4.JPG)

10.accessing the home team name as country and getting the count of it's goals with the condition of where home team goals are grater than or equal to 4 

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/1_q10.1.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/1_q10.2.JPG)


part 2: In this we need to compare the results using RDD and Data Frames 

1.getting year, country, goals scored from worldcups data  

RDD

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/rdd1.1.JPG)

DataFrame

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/rdd1.2.JPG)

2. filter the goals scored grater than 100

RDD:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/rdd2.1.JPG)

Dataframe:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/rdd2.2.JPG)

3. no.of times country hosting the worldcup

RDD:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/rdd3.1.JPG)

Data Frame:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/rdd3.2.JPG)

4.getting the average number of goals:

RDD:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/rdd4.2.JPG)

Data Frame:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/rdd4.1.JPG)


5.getting the results for how many time USA hosts the world cup

RDD:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/rdd5.1.JPG)

Data Frame:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_3/Documentation/rdd5.2.JPG)


*********************************** THANK YOU *****************************************









































