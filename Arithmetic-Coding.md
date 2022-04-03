# Introduction
## Issues with symbol coders
We know that Huffman coding is the best per-symbol encoder. But, there is a fundamental limitation with being per-symbol, which is that the overhead can be 1 bit per symbol over entropy. This can be very significant. One simple case of this is: 
```
p = {A: 0.1, B: 0.9}, H(p) = 0.47
```
Even though the entropy is half a bit, we know that no per-symbol coder can do better than `1` bit per symbol. Thus, we are effectively going to use twice as many bits to encode the source if we use Huffman coding. 

## Possible idea: combining symbols
One possible solution to our problem is making a source out of multiple symbols.. for example if we make a new source out of tuples we get:
```
p2 = {AA: 0.01, AB: 0.09, BA: 0.09, BB: 0.81} 
```
This should perform better as we have a max-overhead of `1` bit for `2` symbols. In this case, Huffman coding tuples gives us the average bits/symbol as `0.65` which is better than `1.0` but still not equal to entropy of `0.47`. We can of course go on and continue and combine three symbols etc. and eventually Huffman coding will converge to the entropy. However, this is computationally in-efficient as the number of symbols increases exponentially. 

Arithmetic coding solves this problem, and essentially has an overhead which is theoretically just `2` bits over the optimal codelength for the entire sequence. Even practically, Arithmetic coding and its variants achieve incredible computational and compression performance. 

## Other benefits of Arithmetic coding
Along with with computationally efficient there are lots of desirable properties which arithmetic coding offers: 
1. `Adaptability` -> Arithmetic coding can use different distributions for different symbols, and still be optimal
2. `model/coding separation` -> As Arithmetic coding is optimal in essentially any scenario, it separates the compression problem into two parts.. coming up with a *model* .. or a distribution for the data, and secondly encoding data using the distribution. Because of optimality of arithmetic coding, for a lot of purposes we can focus on the task of thinking about the *model* for the data

# Theoretical Arithmetic coding
The core idea of Arithmetic coding can be explained using the following two steps: 
1. **STEP I: ** Represent the entire input sequence as an interval `[low, high)` within the interval `[0,1]`
```
|----------------[.......)------------|
0               low     high          1 
```