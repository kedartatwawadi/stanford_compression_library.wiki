**NOTE:** trying out a *new* format (actually  really old, from the days of Galileo, see *Systema cosmicum*).
This is a dialogue between three friends *Brahma, Vishnu and Mahesh* who are trying to understand asymmetric numeral systems 


***

### The Introduction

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

**Brahma:** Okay, lets start the story from the beginning:
Lets say the problem is that we are given a sequence of digits in `[0,9]`, and we want to represent them with a single number `x`. 
Lets say we are given