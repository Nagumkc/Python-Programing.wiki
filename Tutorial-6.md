                                    Tutorial 6
                                Python Programming

***
Name : Nageswara Rao Nandigam

Class ID : 17

***
In-class exercise

***
**1.Create linear regression model for the following table using numpy only.Plot the model using matplotlib.**

code:

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/in-code.PNG)

output:

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/in-out.PNG)

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/in-out2.PNG)

***
Lab Assignment

***
**1)Pick any dataset from the dataset sheet in class sheet and make one prediction model using your imagination –Linear regression.–Logistic regression**

I used Linear regression for diabetes data-set
 
code:

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/lab-1code.PNG)

Output:

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/lab-out.PNG)

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/lab-1.PNG)

***

2)    Solve T Shirt size problem as illustrated in class using any of the clustering  methods. 

I used k-means clustering technique

code:

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/2-code.PNG)

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/2-code2.PNG)

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/2-code3.PNG)

Output:

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/2-out.PNG)

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/2-1.PNG)

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/2-2.PNG)

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/2-3.PNG)

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/2-4.PNG)

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/2-5.PNG)

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/2-6.PNG)

***
3) Explain and give an example of any of the clustering techniques below:

Spectral:

Method #1

1)Partition using only one eigenvector at a time

2)Use procedure recursively and uses 2nd smallest eigenvector to define
optimal cut

3)Recursively generates two clusters with
each cut

Method #2
1) Use k smallest eigenvectors

2) Directly compute k-way partitioning

3) Usually performs better

Example:

Step by step procedure

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/1.PNG)

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/2.PNG)

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/3.PNG)

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/4.PNG)

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/5.PNG)

***
Hierarchical Clustering

Given a set of N items to be clustered, and an N*N distance (or similarity) matrix, the basic process of hierarchical clustering is this:

1)Start by assigning each item to a cluster, so that if you have N items, you now have N clusters, each containing just one item. Let the distances (similarities) between the clusters the same as the distances (similarities) between the items they contain.

2)Find the closest (most similar) pair of clusters and merge them into a single cluster, so that now you have one cluster less.

3)Compute distances (similarities) between the new cluster and each of the old clusters.

4)Repeat steps 2 and 3 until all items are clustered into a single cluster of size N. (*)

Example:

Let’s now see a simple example: a hierarchical clustering of distances in kilometers between some Italian cities. The method used is single-linkage.

Input distance matrix (L = 0 for all the clusters):

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/6.PNG)

The nearest pair of cities is MI and TO, at distance 138. These are merged into a single cluster called "MI/TO". The level of the new cluster is L(MI/TO) = 138 and the new sequence number is m = 1.
Then we compute the distance from this new compound object to all other objects. In single link clustering the rule is that the distance from the compound object to another object is equal to the shortest distance from any member of the cluster to the outside object. So the distance from "MI/TO" to RM is chosen to be 564, which is the distance from MI to RM, and so on.

After merging MI with TO we obtain the following matrix:

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/7.PNG)

min d(i,j) = d(NA,RM) = 219 => merge NA and RM into a new cluster called NA/RM
L(NA/RM) = 219
m = 2

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/8.PNG)

min d(i,j) = d(BA,NA/RM) = 255 => merge BA and NA/RM into a new cluster called BA/NA/RM
L(BA/NA/RM) = 255
m = 3

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/9.PNG)

min d(i,j) = d(BA/NA/RM,FI) = 268 => merge BA/NA/RM and FI into a new cluster called BA/FI/NA/RM
L(BA/FI/NA/RM) = 268
m = 4

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/10.PNG)

Finally, we merge the last two clusters at level 295.

The process is summarized by the following hierarchical tree:

![](https://github.com/Nagumkc/Python-Programing/blob/master/Tutorial%206/Documentation/11.PNG)