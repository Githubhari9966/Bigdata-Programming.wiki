## Lab assignment 2 

### 1.Hive

Hive provides the best infrastructure to store and retrieve the information withe the query execution.
it gives the easy data summarization  and ad-hoc query analysis on large volume of data. Hive is mainly designed to perform the data warehousing tasks.

hive supports primitive and complex data types. 

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_2/documentation/primitive.JPG)

in the given data sets i took superheros data set:

https://www.kaggle.com/claudiodavi/superhero-set/data


creating the database and Hive table with help of queries.

here are the screenshots for the procedure:

**CREATE TABLE superheros (id STRING, name STRING, Gender STRING, Eye_color STRING, Race STRING, Hair_color STRING,
 Height array<INT>,Publisher STRING, Skin_color STRING, Alignment STRING, Weight array<INT>)
 row format delimited fields terminated by ',' stored as textfile.**

data is loaded through the command:

**load data local inpath '/home/cloudera/Downloads/heroes_information.csv' into table superheros;**

here are the screenshots for the quereis:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_2/documentation/hive_q1.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_2/documentation/hive_q2.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_2/documentation/hive_q3.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_2/documentation/hive_q4.JPG)


![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_2/documentation/hive_q5.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_2/documentation/hive%20_q6.JPG)

https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_2/documentation/hive_q7.JPG

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_2/documentation/hive_q8.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_2/documentation/hive_q9.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/BDP%20LAB_ASSIGNMENT_2/documentation/hive_q10.JPG)


solr and cassandra 👍 https://github.com/rmuppala/BigdataProg/wiki/Lab2
















