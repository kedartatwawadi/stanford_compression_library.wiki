## Why stanford compression library?
The Stanford Compression Library is being implemented to aid research in the area of data compression. As students working in the field of data compression, we noticed that although these softwares are used everyday (gzip, jpeg etc); unfortunately there is no good research implementation. 

The goals of SCL are: 
- To provide research implementation of common data compression algorithms
- To provide convenient framework to quickly modify existing compression algorithm and to aid research in the area
- More Selfishly, to understand these algorithms better :) 


## Short Library Intro
The Library consists of 3 main objects. `DataStream`, `Datatransformer` and `DataCompressor`
- **DataStreams:** As the name suggests these are wrappers to represent input/output (and intermediate streams). Some examples of `DataStream` objects are: `BitsStream` -> each entry is 0/1. `UintDataStream` -> each entry is an unsigned int. 
- **DataTransformer:** `DataTransformers` take in as input a `DataStream` and output another `DataStream`. For example: `BitstringToBitsTransformer` splits each input (of the input `DataStream` of type `BitstringDataStream`) to bits. 
- **DataCompressors:** Data Compressors are objects which contain an `encoder_transformer` and an `decoder_transform`. The `encoder_transform` converts the input `DataStream` to the encoded `BitsDataStream`, while the `decoder_transformer` performs the reverse decoding operation. 


As an example, here are the `encoder_transform` and `decoder_transform` for a `FixedBitwidthCompressor` (converts input to a fixed bitwidth) 
```python
        # create encoder and decoder transforms
        # The encoder transformer is represented as a cascade:
        # Example:
        # data = [A,B,B,A,C]
        # Transform-1: Look-up table to get the alphabet index {A: 0, B: 1, C: 2}
        # Transform-2: Uint to bitstring with a fixed width (2 for example) [0 -> 00, 1 -> 01, 2 -> 10]
        # Transform-3: Bitstring to bits: [000 -> 0,0,0]
        self.encoder_transform = CascadeTransformer(
            [
                LookupTableTransformer(self.encoder_lookup_table),
                UintToBitstringTransformer(bit_width=self.bit_width),
                BitstringToBitsTransformer(),
            ]
        )

        # create decoder transform
        # The decoder transform is also a cascade, but in the reverse order
        self.decoder_transform = CascadeTransformer(
            [
                BitsToBitstringTransformer(bit_width=self.bit_width),
                BitstringToUintTransformer(),
                LookupTableTransformer(self.decoder_lookup_table),
            ]
        )
```

More info here: [compressors/baseline_compressors.py](https://github.com/kedartatwawadi/stanford_compression_library/blob/main/compressors/baseline_compressors.py)

## Getting Started

To understand the library, here is a roadmap which might be useful:
1. [core/data_compressor.py](https://github.com/kedartatwawadi/stanford_compression_library/blob/main/core/data_compressor.py): Start by looking at the structure of the `DataCompressor` object . When implementing a compression algorithm, all one has to define are the `encoder_transform` and `decoder_transform`. 
2. [compressors/baseline_compressors.py](https://github.com/kedartatwawadi/stanford_compression_library/blob/main/compressors/baseline_compressors.py): To get a sense of how to implement compression algorithms. Start with the `FixedBitwidthCompressor`
3. The previous file should lead you to look at different `DataTransformer`s. All the best! 


 
