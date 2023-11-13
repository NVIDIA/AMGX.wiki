# Build AmgX

AmgX uses CMake, so you can follow a standard CMake build process.

A key parameter is `CUDA_ARCH`, which accepts the numerical value for the architecture (e.g. 80 for SM80). The parameter currently accepts up to 90.

An example script for building AmgX:

```
#!/bin/bash -ex

BUILD_TYPE=RelWithTraces

mkdir $BUILD_TYPE
cd $BUILD_TYPE

cmake -DCMAKE_INSTALL_PREFIX=../install/ \
   -DCMAKE_C_COMPILER=mpicc \
   -DCMAKE_CXX_COMPILER=mpic++ \
   -DCMAKE_CUDA_HOST_COMPILER=mpic++ 
   -DCUDA_ARCH=90 \
   -DCMAKE_BUILD_TYPE=$BUILD_TYPE ..

make VERBOSE=true -j
make install
```

# Configuration Parameters

## Performance

* `"min_rows_latency_hiding": <number_of_rows>` 
    * declared in the outermost scope of the configuration file (i.e., in the same scope as "config_version": 2)
    * Enables latency hiding that will be disabled after <number_of_rows>
        * Latency hiding overlaps communication and computation, with the <number_of_rows> allowing the feature to be disabled when there is not enough compute to overlap
        * Typically a value of somewhere around 30-50000 is reasonable, but depends upon the problem and GPU

# Helpful API calls

## Output matrix to file

For debugging and sharing test cases, an API call is provided to output matrices to file:

`AMGX_write_system_distributed(const AMGX_matrix_handle mtx, const AMGX_vector_handle rhs, const AMGX_vector_handle sol, const char *filename, int allocated_halo_depth, int num_partitions, const int *partition_sizes, int partition_vector_size, const int *partition_vector)`

