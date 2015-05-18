The `chunking` module is centered around two classes, `chunk` and `chunk_bundle`. These two objects work together as containers to help users split raster computations into smaller parts to either A) process chunks sequentially to avoid RAM limitations by reducing the amount of data stored in memory B) reduce processing times by splitting computation between two or more threads to be executed simultaneously. For programmers, this module is the first step to improving the scalability of any raster process or function. 

#### Examples

##### Usage
The most probable usage of the `chunking` module will be to perform some manipulation on large image data sets involving at least one input raster, and at least one output raster. A simple scenario should start with two `chunk_bundle` instances, one for input and one for output.

```python
     from dnppy.chunking import chunk_bundle

     n_chunks  = 5
     in_rast   = chunk_bundle( in_filepath, n_chunks)
     out_rast  = chunk_bundle( out_filepath, n_chunks)

     in_rast.read()
```
In the code above, `in_filepath` should point to an existing file, but `out_filepath` does not yet need to exist, as it will be created at that location when we invoke `write()`. The next step is to perform the raster manipulations sequentially.

```python
    for in_chunk in in_rast:

        # create each out_chunk as some function of in_chunk
        out_chunk = in_chunk
        
        out_rast.ingest(out_chunk)

    out_rast.write()
```

***
#### Class list

#####`chunk_bundle`
The starting point for splitting a raster into multiple `chunk` objects and accessing those objects. Manages reading and writing of rasters to disk as well as separation into and reassembly of chunks. Methods include `read` , `write`, and `ingest` to replace an existing chunk within the chunk bundle with new data.

#####`chunk`
An individual chunk object. It's attributes are simply a `numpy array` of some raster slice, and an index by which it can be addressed and ordered amongst other `chunk` objects.