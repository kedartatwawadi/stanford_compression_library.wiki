## Why stanford compression library?
The Stanford Compression Library is being implemented to aid research in the area of data compression. As students working in the field of data compression, we noticed that although these softwares are used everyday (gzip, jpeg etc); unfortunately there is no good research implementation which can be tweaked quickly. 

The goals of SCL are: 
- To provide research implementation of common data compression algorithms
- To provide convenient framework to quickly modify existing compression algorithm and to aid research in the area
- More Selfishly, to understand these algorithms better :) 

## Getting Started
Before we dive deep into the library, please make sure you have followed the instructions in the [README](https://github.com/kedartatwawadi/stanford_compression_library) and that all the tests are passing.
Please file an issue if you face problems with the setup.

## Library Structure
The directory structure for the library is as follows:

```
├── LICENSE
├── README.md
├── requirements.txt
├── core
│   ├── data_block.py
│   ├── data_encoder_decoder.py
│   ├── data_stream.py
│   ├── encoded_stream.py
│   └── prob_dist.py
├── compressors
│   ├── baseline_compressors.py
│   ├── golomb_coder.py
│   ├── huffman_coder.py
│   ├── ...
│   └── universal_integer_coder.py
├── external_compressors
│   └── zlib_external.py
└── utils
    ├── bitarray_utils.py
    ├── ...
    └── tree_utils.py
```

The directories are self-explanatory, but here are some more details:
- `/core`: This contains the core part of the library which is common to almost all compressors. For eg: classes to represent input data, encoded bitarrays, Encoders, Decoders
- `/compressors`: This includes compressors implemented natively in SCL. 
- `/external_compressors`: SCL-like interface to external compressors (such as `zlib` etc.) 
- `/utils`: general utility functions for debugging, bitarray manipulation, testing etc. 

## The `core` library

the core library implements all the basic frameworks and classes common to all compressors. We elaborate them below: 
1. [DataBlock](core/data_block.py): 
