TODO: this is not final version, will clean this is up shortly.




## Range coder v2

Also called "Russian range coder" in certain places, e.g., at http://cbloomrants.blogspot.com/2008/10/10-05-08-5.html. This is the range coder
used in PPMd and is somewhat less optimal since it just sort of gives up when facing underflow and simply releases bytes without trying to figure out if the ultimate range is above or below mid. Bloom suggests possible optimization for this in https://cbloomrants.blogspot.com/2008/10/10-06-08-followup-on-russian-range-coder.html. 

We implement here the version as described in https://sachingarg.com/compression/entropy_coding/64bit/ (code at https://sachingarg.com/compression/entropy_coding/64bit/code/entropy/range32.cpp) which is the standard version as described in Blooms first post above.

The range coder as described on Wikipedia (https://en.wikipedia.org/w/index.php?title=Range_coding&oldid=1069851861) is very similar to this approach.

https://web.archive.org/web/20020420161153/http://www.softcomplete.com/algo/pack/rus-range.txt

### Normalization

1. if low and low+range have same top byte we can already output because now we know the range is completely contained in this.
another way to write this is that the XOR of low and low+range is less than self.TOP (meaning all bits in top byte must be same).                 # in terms of range the right way to think about this while loop:
Think of the total possible range being divided into 256 partitions where a partition corresponds to a top byte value. Here, we have the range lying completely within one partition so we know the top byte can be safely released and we can just focus on working within the partition with higher resolution.


2. we are at a point where the range is too small but the top byte of low and high do not match. This means that we have a very small range but it spans two partitions defined by the top byte equality. More precisely (for 32 bit example), this can only happen when low is
like 0xXXFFXXXX and high is like 0xXX00XXXX where the top byte of high is one more than the top byte of low. To solve this we set the new range to be (self.MASK-low)&(self.BOTTOM-1) which basically brings down high to the byte boundary. After this we can release a byte and continue with the loop. Some examples below (32 bit case):

```
                # old_low: 0xabffacdd
                # old_range: 0xfff0
                # old_high: 0xac00accd
                # range_after_step 0x5323
                # high_after_step 0xac000000
                # byte_released 0xab
```
```
                # old_low: 0xabffffff
                # old_range: 0x54
                # old_high: 0xac000053
                # range_after_step 0x1
                # high_after_step 0xac000000
                # byte_released 0xab
```


Not completely understood points:
1. Why is bottom chosen as 2^16 (for 32 bit arithmetic)? Note that bottom determines the max sum of 
   frequencies and we do not allow range to go below this. Clearly too high and too low values
   have issues (too frequent normalization/loss vs. too low resolution in probabilities). Is
   2^16 the only value that would work? Is there a significance to it being byte aligned (i.e., 16=2*8)?

   Based on testing, setting bottom to 2^20 also works fine, but the gap to entropy is slightly higher.
