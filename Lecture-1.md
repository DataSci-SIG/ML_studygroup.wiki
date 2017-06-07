# Introduction

"Learning from data" is a technique used when there is no mathematical solution to a problem, but there is data available to formulate an empirical solution.

Phrased another way, learning from data allows one to utilize a data set to reduce a set of hypotheses to its most like member(s).

To build intuition, consider the situation in which a bank needs to determine whether or not to issue a loan to a prospective customer.  The decision will be based on the customer's attributes, which may include
* Salary
* Total debt
* Credit score

# The Perceptron Model 

A very simple model for learning is the perceptron, which weights each feature, sums these adjusted values, and compares this sum to a threshold.  

In our example, if a customer's attributes, after being weighted by their importance, sum to an appropriate level, the bank will decide to issue a loan.

The Perceptron Learning Algorithm (PLA) is a simple iterative method of finding a line to divide linearly separable data points.

The algorithm can be summarized as these steps:
* Plot linearly separable data points 
* Choose an arbitrary starting weight vector, which can be plotted as a separating line
* Choose a point that is incorrectly classified by the PLA algorithm
* Update the weight vector using the equation w(t + 1) = w(t) + y(t) * x(t), where
    * w(t) is the weight vector at iteration t
    * y(t) is the correct classification of the point (1 or -1)
    * x(t) is the coordinates of the point

It can be proven that this algorithm will always find a weight vector that will accurately divide linearly separable data points.

[This article](https://datasciencelab.wordpress.com/2014/01/10/machine-learning-classics-the-perceptron/) presents an implementation of the perceptron learning algorithm in Python, complete with GIFs of the update process.

# Types of Learning

## Supervised Learning

Supervised learning involves data in which the correct output is known.

This type of learning includes continuous output, categorical output, and, arguably, time series output.

A generalization of typical supervised learning tasks is reinforcement learning.
* This situation arises when a learner's output can be "graded" on a continuum of quality
* Typically, environmental cues are used to assess the quality of a learner's response
* Games such as Backgammon and Go are great examples
    * In general, there is no optimal move at a given time
    * The overall strategy of a player dictates the efficacy of one particular action

## Unsupervised Learning

Unsupervised learning involves situations in which data points are not tagged with a correct response.

This so-called *unlabeled data* likely still has structure and patterns embedded in it.

Unsupervised learning includes a number of techniques to identify these underlying patterns.

These techniques are also used to create higher-level representations of a data set.

