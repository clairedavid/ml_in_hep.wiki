[XGBoost Algorithm Explained in Less Than 5 Minutes](https://medium.com/@techynilesh/xgboost-algorithm-explained-in-less-than-5-minutes-b561dcc1ccee)

Log Book — XGBoost, the math behind the algorithm
https://towardsdatascience.com/log-book-xgboost-the-math-behind-the-algorithm-54ddc5008850

XGBoost explained
https://dimleve.medium.com/xgboost-mathematics-explained-58262530904a 

## Gradient Boost

YouTuBe: https://www.youtube.com/watch?v=3CC4N4z3GJc

Contrary to AdaBoost, which builds another stump based on the errors made by the previous stump, Gradient Boosting starts by making a single leaf, instead of a tree or stump.
This leaf represents an initial guess for the /!\ weights of all the samples.

Then Gradient Boost makes a tree. Larger than a decision stump (nb leaves between 8 and 32).

GB scales all trees by the same amount.
Then GB builds another tree based on the errors made by the previous tree.
Then scales the trees... and continues to build trees in this fashion.

Pseudo residual (based on Lin Reg): diff between observed and predicted values.
Pseudo in Gradient Boost as we are not in lin reg.

Build a tree predicting the pseudo residuals.

Leaves nb restriction => fewer leaves than residuals.
Replacing residuals with their average?
Now ... (adding trees)

Low bias but very high variance.
Gradient Boost deals with this by using a learning rate.

empirical evidence shows that taking lots of small steps in the right direction 
results in better predictions  with a testing dataset, i.e. lower variance.





