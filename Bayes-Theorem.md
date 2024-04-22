# Bayes Theorem as a trivial consequence of the chain rule of probability theory
Recall that the chain rule of probability states that:  

$$
P(A_1 \cap A_2 \cap .. \cap .. A_n) = P(A_1)P(A_2 | A_1)P(A_3 | A_2 \cap A_1) ... P(A_n | A_{n-1} \cap .. \cap .. A_1)
$$  

So,  

$$
P(A \cap B) = P(B | A)P(A)
$$  

Which can also be written as:  

$$
P(B \cap A) = P(A | B)P(B)
$$  

Now we can derive Bayes Theorem by simply equating the two joint probabilities:  

$$
P(B | A)P(A) = P(A | B)P(B)
$$  

And rewriting the equation as:  

$$
P(A | B) = \frac{P(B | A)P(A)}{P(B)}
$$  

# The great Bayes example  
This example is often used to demonstrate Bayes Theorem:    
Suppose 1 in 10,000 people have disease D.  
The test for disease D has a 99% accuracy.
You have tested positive. What is the probability that you have disease D?  

$$
P(D | testPositive) = \frac{P(testPositive|D)P(D)}{P(testPositive)} 
$$  

We know that the test has a 90% accuracy, meaning that:  

$$
P(testPositive|D) = .99
$$  

It is also given that 1 in 10,000 people have the disease, so:  

$$
P(D) = .0001
$$  

So, what is left is the denominator which must include both false positives and true positives  

$$
P(testPositive) = P(testPositive | D)P(D) + P(testPositive | !D)P(!D)
$$  

We know that since 1 in 10,000 has the disease, 9,999 in 10,000 do not.  
We know that since the test has a 99% accuracy, that 1% of the time it returns a false positive  
So,  

$$
P(!D) = .9999
$$  

And  

$$
P(testPositive | !D) = .01
$$  

Now, we can solve for the probability of actually having the disease, which in this example is 1%



# References
https://en.wikipedia.org/wiki/Chain_rule_(probability)  
Some examples of mis-diagnosis:  
https://www.newsnationnow.com/danabramslive/mom-chemotherapy-cancer-misdiagnosis/  
https://nypost.com/2018/08/22/man-misdiagnosed-with-cancer-sues-after-planning-funeral/