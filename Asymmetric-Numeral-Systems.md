**NOTE:** trying out a *new* format (actually  really old, from the days of Galileo, see *Systema cosmicum*).
This is a dialogue between three friends *Brahma, Vishnu and Mahesh* who are trying to understand asymmetric numeral systems 


***

### The Pre-intro

**Vishnu:** I have been trying to read the paper [Asymmetric Numeral Systems](https://arxiv.org/abs/0902.0271) (ANS) by Jarek Duda, but have not made any progress. Have either of you made any progress? 

**Mahesh:** Yeah, it is driving me nuts, only if someone could tell me the TL;DR. 

**Brahma:** Well, I did read it. In fact I have been trying to understand it on-and-off since the past 4-5 years. Seems like I finally understood it. I have still not understood the original paper, but here are some blogs by some fantastic researchers in the area of compression. I found their blogs to be the most useful. 
Here are links to their write-ups on ANS
1. Fabian Giesen: https://fgiesen.wordpress.com/2014/02/02/rans-notes/
2. Charles Bloom: https://cbloomrants.blogspot.com/2014/02/02-18-14-understanding-ans-conclusion.html
3. Yann Collet: http://fastcompression.blogspot.com/2013/12/finite-state-entropy-new-breed-of.html

I would recommend starting with Fabian's blog. He talks specifically about `rANS`, which is one of the many variants of compressors introduced by Jarek. I found the specificity simpler to start with. 
All the best! I have to now go and *meditate*. 

**Mahesh:** Well hold on! I will look at these links in detail, but can you maybe give a short intro?

**Brahma:** Hmm, alright! The ANS paper introduces a set of new compression algorithms, namely the `rANS` (range-ANS) and `tANS` (table-ANS) compression algorithm. To be more precise `rANS` and `tANS` are actually a family of compression methods which provide a good tradeoff between compression and speed. 

I found it is easier to start with `rANS` and then develop `tANS` as a consequence of optimizations under certain parameter regimes. This is in-fact the path which Fabian and Charles choose in their blogs, Yann chooses the reverse path of directly tackling `tANS`, which is also interesting in itself!

**Vishnu:** Sounds good! But even before we go there, can you explain why the name of the paper: *Asymmetric Numeral Systems*?

***

### The Introduction

**Brahma:** Okay, lets start the story from the beginning:
Lets say the problem is that we are given a sequence of digits in `[0,9]`, and we want to represent them with a single number `x`. 
Lets say we are given the sequence `3,2,4,1,5`. Then how can we form a single number representing them? 

**Vishnu:** Umm, isn't this trivial? If we are given digits `3,2,4,1,5`, I can just form the number `x = 32415`
**Brahma:** Thats right! this is what we do everyday in our lives. Lets however try to understand what we just did in a different way. What we are actually doing is the following: We are starting with the *state* `x = 0`, and then updating it as we see each symbol: 
```
x = 0  # <-- initial state
x = x*10 + 3 # x = 3
x = x*10 + 2 # x = 32
...
x = x*10 + 5 # x = 32415
```
Thus, during the *encoding* we are start with state `x=0`, and then it increases as `x = 0, 3, 32, 324, 3214, 32145` as we *encode* the symbols. 
Can either of you tell me how would you decode back the sequence if I give you the final state `32145`? 

**Mahesh:** Sure, the we can decode the sequence as: 
```
symbols = []
x = 32145 # <- final state

# repeat 5 times
s, x = x%10, x//10  # s,x = 5, 3214
symbols.append(s) 

```
at the end, you would get `symbols = [5,4,1,2,3]`.. which would need to be reversed to get your input sequence. 

**Brahma:** Precisely! Notice that during the decoding, we are just reversing the operations, i.e: the `encode_step` and `decode_step` are exact inverses of each other. Thus, the state sequence we see is `32145, 3214, 321, ..., 3` is the same as during encoding, but in the reverse order. 
```python
def encode_step(x,s)
   x = x*10 + s
   return x

def decode_step(x)
   s = x%10 # <- decode symbol
   x = x//10 # <- retrieve the previous state
   return (s,x)
```
We have until now spoken about representing an input sequence of digits using a single state `x`. But how can we turn this into a compressor? We need a way to represent the final state `x` using bits.

**Mahesh:** That is again quite simple: we can just represent `x` in binary using `ceil(log_2[x]))` bits. For example in this case:
`32145 = 111110110010001`. Our "encoder/decoder" can be written as: 

```python

## Encoding
def encode_step(x,s)
   x = x*10 + s
   return x

def encode(symbols):
    x = 0 # initial state
    for s in symbols:
        x = encode_step(x,s)
    
    return to_binary(x)    

## Decoding

def decode_step(x)
   s = x%10 # <- decode symbol
   x = x//10 # <- retrieve the previous state
   return (s,x)

def decode(bits, num_symbols):
   x = to_uint(bits) # convert bits to final state

   # main decoding loop
   symbols = []
   for _ in range(num_symbols):
       s, x = decode_step(x)
       symbols.append(s)
   return reverse(symbols) # need to reverse to get original sequence
```

**Brahma:** Thats right Mahesh! Can you also comment on how well your "compressor" is compressing data?

**Mahesh:**: Let me see: if we look at the `encode_step`, we are increasing it by a factor of 10 `x_next <- 10*x`. There is the small added symbol `s`, but it is quite small, compared to the state `x` after some time. As we use `~ log_2(x)` bits to represent the state. Increasing it 10 times, we are using `~log_2(10)` bits per symbol. 
**Vishnu:** I see! So, we are effectively using around `log_2(10)` bits per symbol. I think that is *optimal* if all our digits `[0,9]` are equiprobable and have probability `1/10` each. But, what if the symbols are not equi-probable? I think in that case this "compressor" might do a bad job.

**Brahma:** Good observation Vishnu! That is precisely correct. One thumb-rule we know from Information theory is that if a symbol occurs more frequently, it should use less bits than the symbol which occurs less frequently. In fact, we know that on average a symbol `s` with probability `prob[s]` should *optimally* use `log_2 (1/prob[s])` bits. 
Let me even put this thumb-rule in a box to emphasize:
```
avg. optimal bits for a symbol s = log_2 (1/prob[s])
```
Notice that our compressor is using `log_2(10) = log_2(1/10)`, which validates the fact that our compressor is optimal if our symbols have probability `1/10`, but otherwise it is not. 

**Vishnu:** I see! Thats a very useful thumb rule. I think our compressor will be "fixed" if the `encode_step` increases the state `x` as:
`x_next ~ x* (1/prob[s])`. In that case, I think effectively our symbol s is using `log_2(1/prob[s])` bits. 

**Brahma:** Very good Vishnu! I think you have got the correct intuition here. In fact this is the core idea behind `rANS` encoding. Ohh, to answer Mahesh's question: what we were doing with our "compressor" was our usual `Symmetric Numeral System`, where the probability of all symbols is the same. We will now be discussing the `Asymmetric Numeral Systems` which will handle the case where the digits don't have the same probability. 

**Mahesh:** Ahh, cool! I now understand the title of the paper :)

***

### Theoretical rANS

**Brahma:** Okay, before we go into the details of `rANS`, lets define some notation: as `x` is an integer, lets represent `prob[s]` using rational numbers:
```
prob[s] = freq[s]/M
```
where `M = freq[0] + freq[1] + ... + freq[9]`. Here `freq[s]` is also called the "Frequency" of symbol `s`. Lets also define `cumul[s]`, the cumulative frequency: 



