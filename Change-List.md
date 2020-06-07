## 07/06/2020

- Implemented proper fallback for internal memory types. Fixes mac OS allocation errors.
- Defining `VUDA_STD_LAYER_ENABLED` on MacOS now enables `VK_LAYER_KHRONOS_validation` instead of `VK_LAYER_LUNARG_standard_validation`.
- `cudaHostAlloc` with `cudaHostAllocWriteCombined` now correctly allocates memory with `HOST_VISIBLE` and `HOST_COHERENT`, while `cudaMallocHost`/`cudaHostAlloc` now correctly allocates `HOST_CACHED` memory (if it exists).
- If a memory type with HOST_CACHED exists it is now used on systems where it is available even though it is not `HOST_VISIBLE`, i.e. flush and invalidate are now in place.

## 09/04/2020

- VUDA [Wiki](https://github.com/jgbit/vuda/wiki/) introduced.
- CUDA function wrapper (vuda_runtime.hpp), enabling porting of and comparison with CUDA.
- VUDA now looks for queue families dedicated to compute and transfer.
- Deleting a node in the binary search tree that holds device pointers is now a copy free operation.
- Device query sample.

## Previous changes

| Date       | Changes                                                      |
| ---------- | ------------------------------------------------------------ |
| 23/11/2019 | support for embedded kernels, embedded kernel sample         |
| 15/10/2019 | internal state and memory allocation improvements, shared memory sample |
| 20/12/2018 | data structure for managing descriptor set and command buffer pool allocations |
| 25/11/2018 | Makefiles and gcc conformity                                 |
| 13/11/2018 | virtual alloc for local device mem, one buffer per mem alloc, vuda::events, sync memcpy conformity, bandwidthtest, julia set |
| 25/10/2018 | memory allocator introduced: mallocHost, hostAlloc,  optimized memory transfers, (comparable speeds with cuda in simple  vector addition) |
| 17/10/2018 | kernel interface updated: kernel specialization, arbitrary arguments |
| 06/10/2018 | initial commit                                               |