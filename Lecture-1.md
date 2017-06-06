"Learning from data" is a technique used when there is no mathematical solution to a problem, but there is data available to formulate an empirical solution.

To build intuition, consider the situation in which a bank needs to determine whether or not to issue a loan to a prospective customer.  The decision will be based on the customer's attributes, which may include
* Salary
* Total debt
* Credit score

A very simple model for learning is the perceptron, which weights each feature, sums these adjusted values, and compares this sum to a threshold.  

In our example, if a customer's attributes, after being weighted by their importance, sum to an appropriate level, the bank will decide to issue a loan.

Mathematically, the perceptron's decision process can be represented as
$h(\textbf{x}) = sign((\sigma w_i x_i) + b)$

