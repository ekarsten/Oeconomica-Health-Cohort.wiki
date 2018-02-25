# What is least squares regression?

When we have a set of data, and we want to estimate the relationship between some input variables and an output variable, we can use a technique called least squares regression. Let's say that we think that the relationship between age and health is linear. Then we might say that we can predict `helath = a + b * age + e_i` where `a` is health level at birth, `b` is the amount that health declines each year of life, and `e_i` is some error term for how far our prediction is from a given observed data point`i`. The goal of least squares regression is to find an `a` and a `b` such that we minimize the sum of all the squares `e_i` terms. This way we are building a model that accurately reflects the data we have.

# Data

We will be using NHIS survey data from IPUMS. See previous tutorials for how to cite and download it.

# Step 1

Merge the code for this lesson into your branch.

# Step 2

Now open up the lesson 6 R file that you just merged into your branch and run the code in it to understand what it does. Follow the commented instructions for places where you should be writing your own code.

# Step 3

Now this assignment is a fun one. In the last lesson, you looked for interesting trends by visualizing data with ggplot. Now we are going to model some of those trends and estimate their significance!