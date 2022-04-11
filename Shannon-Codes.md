@tpulkit @shubhamchandak94 I think I understand how Shannon Codes work, and why they are prefix free: 

1. There are two ways of thinking about PrefixFree codes. One way is the binary tree form. Another is thinking in terms of the unit-interval. Each codework of a prefix free code essentially occupies an interval `[low, high)` on the `[0,1]` interval, where 
```
low = 0.codeword # for example: codeword = 10 -> low = 0.10
high = low + 2^{-codelen}
```
For example, if codewords are `[A: 0, B: 10, C: 11]`, then the unit interval looks like
```
|-----------A---------------)|------B------)|-------C-----)|
              0                           10                 11    
 ```
This is because all the codewords starting with say `10` are.. `10xxxxxx...`. Looking in terms of floating points.. 
```
0.10 <= 0.10xxxxxxxxxxx < 0.101111111111111...  = 0.11 = 0.10 + 2^{-2}
```
It is thus clear that is prefix-free then the intervals `[low, high)` corresponding to each codeword will be disjoint
2. As a nice side-benefit, this also very intuitively proves the Kraft-inequality: as the size of each interval is `2^{-codelen}`

```
\sum_{codes} 2^{-codelen} <= 1
```

3. Coming back to Shannon codes, sorting of the probabilities is critical to ensure prefix-free ness. 
Lets say `p1 >= p2 >= p3 >= ...` , `c1 = 0, c2 = p1, c3 = p1 + p2 ...`. Lets start with coding symbol 1: 
As we encode symbol with length `l1 = ceil(-log(p1))`, the interval for symbol1 = [low1, high1) is going to have the property:
```
0 = low1 < high1 <= p1=c2
```
Now when we encode symbol 2, we know that it will have length `l2 = ceil(-log(p2))` and hence interval size `2^{-l2} = high2 - low2`, but we don't know where the interval will start. If `low2 < high1` then we have a problem at hand... 

Lets assume that `low2 < high1`
Then
```
low2 < high1 <= c2 < high2
```

Now, we know one property of the interval which is that all the floating point numbers in the interval `[low2, high2)` start with the same prefix, which is `0.low2`. Thus, even the floating point value `high1` should start with `0.low2`.. but this is not possible as `high1` has a shorter codelength (thanks to sorting the probabilities).. this is a contradiction. 



