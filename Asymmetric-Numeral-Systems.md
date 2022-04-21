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
where `M = freq[0] + freq[1] + ... + freq[9]`. Here `freq[s]` is also called the "Frequency" of symbol `s`. Lets also define `cumul[s]`, the cumulative frequency. i.e: 
```
cumul[0] = 0
cumul[1] = freq[0]
cumul[2] = freq[0] + freq[1]
...
cumul[9] = freq[0] + freq[1] + ... + freq[8]
```

For example:  if we limit ourselves to only the digits `{0,1,2}`:
```
freq -> [3,3,2], M = 8
cumul -> [0,3,6]
prob -> [3/8, 3/8, 2/8]
```

Is this setting clear? 

**Vishnu:** Yes, yes, basically you are just representing everything with integers. Lets go ahead! 
**Brahma:** Haha allright! Okay, so the `rANS` encoding follows the exact same pattern we saw earlier. i.e.
We still start from state `x=0` and then update the state every time we see a new symbol. The main difference is that our `encode_step` doesn't just do `x*10 + s`; we do something slightly more intricate here: 

```python

## Encoding
def rans_base_encode_step(x,s)
   # add details here
   return x

def encode(symbols):
    x = 0 # initial state
    for s in symbols:
        x = rans_base_encode_step(x,s)
    
    return to_binary(x)    
```
Any guesses on what the `rans_base_encode_step(x,s)` should be? 

**Mahesh:** I think based on our discussion earlier, for *optimal* compression we want the state `x` to roughly increase as `x_next <- x/prob[s]`. Thus, in the notation you defined, I would say there has to be a term something similar to: 
```
x_next ~ (x//freq[s])*M
```

**Brahma:** Very good Mahesh! In fact the true `rans_base_encode_step` is as follows:

```python

## Encoding
def rans_base_encode_step(x,s)
   x_next = (x//freq[s])*M + cumul[s] + x%freq[s]
   return x_next
```

Lets take a concrete example: If we consider our example distribution:
```
symbols = [0,1,2]
freq -> [3,3,2], M = 8
cumul -> [0,3,6]
```
and the sample input as `[1,0,2,1]`, then the encoding proceeds as follows:

```python
step 0: x = 0
step 1: s = 1 -> x = (0//3)*8 + 3 + (0%3) = 3
step 2: s = 0 -> x = (3//3)*8 + 0 + (3%3) = 8
step 3: s = 2 -> x = (8//2)*8 + 6 + (8%2) = 38
step 4: s = 1 -> x = (38//3)*8 + 3 + (38%3) = 101
```

Any observations: 
**Vishnu:** One thing I noticed is that, if we choose the uniform probability scenario where `prob[s] = 1/10, for s in [0,9]` i.e. `freq[s] = 1, M = 10`, then we reduce to the symmetric numeral system formula!

```
# state update
x_next = (x//freq[s])*M + cumul[s] + x%freq[s]

# substitute freq[s] = 1, M = 10
x_next = x*10 + s
```

**Brahma:** Good observation Vishnu! We indeed reduce to the symmetric numeral system, if all the probabilities are equal; which is good news! 
Okay, now that we have understood the encoding, lets try to understand the decoding. The decoding also proceeds in a similar fashion: 

We start with the final state `x` and in each step try to decode the symbol and the previous state. 

```python
def rans_base_decode_step(x)
   # perform decoding
   
   return (s,x_prev)

def decode(bits, num_symbols):
   x = to_uint(bits) # convert bits to final state

   # main decoding loop
   symbols = []
   for _ in range(num_symbols):
       s, x = rans_base_decode_step(x)
       symbols.append(s)
   return reverse(symbols) # need to reverse to get original sequence
```

Any thoughts on how the decoding might proceed?

**Mahesh:** Let me give it a shot: Essentially we just want to find the inverse of the `rans_base_encode_step` right? 
So let me start by writing that down:
```python
x = (x_prev//freq[s])*M + cumul[s] + (x_prev % freq[s])
```
essentially given `x` we want to retrieve the symbol `s` and `x_prev`... but, I am not sure how to make progress (:-|)

**Brahma:** Good start Mahesh. Let me give you a hint, we can write the encoding step as follows: 

```python
block_id = x_prev//freq[s]
slot = cumul[s] + (x_prev % freq[s])
x = block_id*M + cumul[s] + slot
```
One thing to notice is that `0 <= slot < M`, as:
```python
slot = cumul[s] + (x_prev % freq[s])
     < cumul[s] + freq[s]
     <= M
```
Does this help? 

**Mahesh:** Aha! yes, I think as `slot < M`, one can think of it as the remainder on dividing `x` with `M`. So, I can retrieve the `block_id` and `slot` as:

```python
# encode step 
x = block_id*M + cumul[s] + slot

# decode step:
block_id = (x//M)
slot = (x%M)
```

**Brahma:** Good job Mahesh! That is a good first step. Vishnu, can you go ahead and retrieve `s, x_prev` from `slot, block_id`? 

**Vishnu:** Let me give it a shot: we know that `0 <= slot < M`. But we know a bit more about the slot: 
```python
slot = cumul[s] + (x_prev % freq[s])
     < cumul[s] +  freq[s]
     = cumul[s+1]

Thus, 
cumul[s] <= slot < cumul[s+1]
```
So, once we obtain the `slot`, we can just do a linear/binary search over the list `[cumul[0], cumul[1], ... cumul[9], M]` to decode `s`. 
Once we have decoded the symbol `s`, we know `freq[s], cumul[s]`. So, we can decode `x_prev` as:

```python
x_prev = block_id*freq[s] + slot - cumul[s]
```

Thus, the decoding can be described as follows:
```python
def rans_base_decode_step(x)
   # Step I: find block_id, slot
   block_id = x//M
   slot = x%M
   
   # Step II: Find symbol s
   s = find_bin(cumul_array, slot) 
   
   # Step III: retrieve x_prev
   x_prev = block_id*freq[s] + slot - cumul[s]

   return (s,x_prev)
```

**Brahma:** Absolutely correct Vishnu! That is very precise. So that we all are on the same page, lets again go through our example: 
```
symbols = [0,1,2]
freq -> [3,3,2], M = 8
cumul -> [0,3,6]
```
and the sample input as `[1,0,2,1]` -> final state `x = 101`

Lets see how the decoding goes:
```
x = 101

# Step I
block_id = 101//8 = 12
slot = 101%8 = 5

# Step II
cumul_array = [0, 3, 6, 8]
as 3 <= slot < 6, the decoded symbol is 1

# Step III
x_prev = 12*3 + 5 - 3
x_prev = 38
```

Voila! we have thus decoded `s=1, x_prev=38`. We can now continue to decode other symbols. To summarize, here are our full encode decode functions: 

```python

####### Encoding ###########

def rans_base_encode_step(x,s)
   x_next = (x//freq[s])*M + cumul[s] + x%freq[s]
   return x_next

def encode(symbols):
    x = 0 # initial state
    for s in symbols:
        x = rans_base_encode_step(x,s)
    
    return to_binary(x) 

####### Decoding ###########
def rans_base_decode_step(x)
   # Step I: find block_id, slot
   block_id = x//M
   slot = x%M
   
   # Step II: Find symbol s
   s = find_bin(cumul_array, slot) 
   
   # Step III: retrieve x_prev
   x_prev = block_id*freq[s] + slot - cumul[s]

   return (s,x_prev)

def decode(bits, num_symbols):
   x = to_uint(bits) # convert bits to final state

   # main decoding loop
   symbols = []
   for _ in range(num_symbols):
       s, x = rans_base_decode_step(x)
       symbols.append(s)
   return reverse(symbols) # need to reverse to get original sequence

```

**Mahesh:** Great! I think, I now understand the `rANS` base encoding and decoding step quite well. Essentially, we are increasing the state by approximately `x_next ~ x/prob[s]` as needed to be *optimal*, but we are doing it in a smart way, so that we can follow our steps backwards and retrieve the encoded symbols and state. 

One think I noticed is that, as the state is growing by a factor of `~ 1/prob[s]` at every step.. it is growing exponentially, and practically would surpass the 64-bit (or 32-bit) limit on computers. So, I think that is the reason you are calling this *theoretical rANS*. I think there is still some work left to make this algorithm practical. 

**Brahma:** Yes, that is correct Mahesh; the state `x` does increase exponentially. For example, in our example it increases as `0, 3, 8, 38, 101, ...`. Thus we need to somehow limit the state from growing beyond a certain limit. That is however a story for some other day. Let me leave you both here to re-think the base `rANS` steps! 

**Mahesh, Vishnu:** Thank you Brahma! See you next time!

***

### Streaming rANS

**Brahma:** Okay, hope you guys had time to revise on the base `rANS` step. Lets now talk about how to make it practical. As you recall, every time we call the the `x = rans_base_encode_step(x,s)`, we are typically increasing the state `x` exponentially. Thus, we need some way to limit this growth.
 
The methodology employed by Jarek Duda in his paper is ingenious, but at the same time quite simple. The goal is to limit the state `x` to always lie in a pre-defined range `[L,H]`. Let me write-down the pseudo-code, and then we can discuss the details. 
```python
def shrink_state(x):
   # initialize the output bitarray, and shrunk state
   out_bits = BitArray()

   # shrink state until we are sure the encoded state will lie in the correct interval
   while rans_base_encode_step(x,s) not in Interval[L,H]:
       out_bits.append(x%2)
       x = x//2
   return x, out_bits

def encode_step(x,s):
   # shrink state x before calling base encode
   x_shrunk = shrink_state(x, s)

   # perform the base encoding step
   x_next = rans_base_encode_step(x_hat,s)
   
   return x_next

def encode(symbols):
    x = L # initial state
    encoded_bitarray = BitArray()
    for s in symbols:
        x, out_bits = encode_step(x,s)

        # note that after the encode step, x lies in the interval [L,H]
        assert x in Interval[L,H]
        
        # add out_bits to output
        encoded_bitarray.prepend(out_bits)
    
    # add the state at the beginning
    encoded_bitarray.append(to_binary(x))
    return encoded_bitarray
``` 
Any thoughts Vishnu?

**Vishnu:** Whoa! That is a lot of code; give me a minute to parse the changes... Let me start by summarizing what changed from before
1. If we look at the `encode` function first, I see that you started by initializing state `x=L` (and not to `0`, as earlier) in the `encode` function. I believe this is to ensure the state `x` lies in `[L,H]` in the beginning. I see you have added an `assert x in Interval[L,H]`, after the call to `encode_step`. Thus both the input state to the `encode_step` and its output always lie in the interval `[L,H]`. 
2. Lets now look at the `encode_step` function, we still have the `rans_base_encode_step(x_shrunk,s)` call as before; but before this base encode step, we seem to modify the state `x -> x_shrunk` using the `shrink_state(x)` function call, which as the name suggests is probably making the state smaller. 

Oh! I think I understand intuitively what is happening: We know that the input state `x` to `encode_step` lies in the range `[L,H]`. We also know that typically `rans_base_encode_step` increases the state; Thus, to ensure `x_next` lies in `[L,H]`, we shrink `x -> x_shrunk` beforehand.  

**Brahma:** Good observations Vishnu: the main function of `shrink_state` is indeed to reduce the state `x -> x_shrunk`, so that *after* encoding symbol `s` using the base encode step, `x_next` lies in `[L,H]`. 
