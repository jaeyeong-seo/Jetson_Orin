# jetson_orin_profile

Jetson Orin v3 RV64 SimX configuration with a 60-cycle L2 link and 32 D-cache MSHR entries per bank.

The profile uses a bypassed L2 and a shared 4 MiB L3 as its last-level cache.

## Table of Contents

- [name](#name)
- [description](#description)
- [xlen](#xlen)
- [core](#core)
- [chip](#chip)
- [platform](#platform)
- [reference](#reference)
- [sources](#sources)

## `name`

`jetson_orin_v3`

## `description`

Jetson Orin v3 RV64 configuration for SimX.

## `xlen`

`64`

## `core`

### `VX_CFG_NUM_WARPS`

`48`

### `VX_CFG_NUM_THREADS`

`32`

### `VX_CFG_ISSUE_WIDTH`

`4`

### `VX_CFG_NUM_ALU_LANES`

`16`

### `VX_CFG_NUM_FPU_LANES`

`32`

### `VX_CFG_NUM_LSU_LANES`

`8`

### `VX_CFG_FDIV_PE_RATIO`

`1` (default)

### `VX_CFG_FSQRT_PE_RATIO`

`1` (default)

### `VX_CFG_FCVT_PE_RATIO`

`1` (default)

### `VX_CFG_FMA64_PE_RATIO`

`1` (default)

### `VX_CFG_DCACHE_SIZE`

`196608`

### `VX_CFG_DCACHE_NUM_BANKS`

`4`

### `VX_CFG_FETCH_WIDTH`

`4`

### `VX_CFG_LMEM_LOG_SIZE`

`18`

### `VX_CFG_LMEM_SIZE`

`167936`

### `VX_CFG_LMEM_NUM_BANKS`

`16`

### `VX_CFG_VM_ENABLE`

`true`

### `VX_CFG_EXT_A_ENABLE`

`true`

### `VX_CFG_EXT_ZACAS_ENABLE`

`true`

### `VX_CFG_EXT_ZFHMIN_ENABLE`

`true`

### `VX_CFG_EXT_TFU_ENABLE`

`true`

### `VX_CFG_NUM_TFU_LANES`

`16`

### `VX_CFG_EXT_TCU_ENABLE`

`true`

### `VX_CFG_TCU_TF32_ENABLE`

`true`

### `VX_CFG_TCU_INT8_ENABLE`

`true`

### `VX_CFG_TCU_INT4_ENABLE`

`true`

### `VX_CFG_TCU_SPARSE_ENABLE`

`true`

### `VX_CFG_NUM_BARRIERS`

`16`

### `VX_CFG_EXT_TEX_ENABLE`

`true`

### `VX_CFG_DCACHE_NUM_WAYS`

`6`

### `VX_CFG_SIMD_WIDTH`

`32`

### `VX_CFG_NUM_OPCS`

`1`

### `VX_CFG_NUM_GPR_BANKS`

`4`

### `VX_CFG_NUM_ALU_BLOCKS`

`4`

### `VX_CFG_NUM_FPU_BLOCKS`

`4`

### `VX_CFG_FPU_QUEUE_SIZE`

`8`

### `VX_CFG_NUM_LSU_BLOCKS`

`4`

### `VX_CFG_NUM_SFU_BLOCKS`

`1`

### `VX_CFG_NUM_TCU_BLOCKS`

`4`

### `VX_CFG_FMA_LATENCY`

`4`

### `VX_CFG_NUM_TCU_LANES`

`32`

### `VX_CFG_ICACHE_SIZE`

`131072`

### `VX_CFG_ICACHE_LINE_SIZE`

`64`

### `VX_CFG_ICACHE_SECTOR_SIZE`

`64`

### `VX_CFG_DCACHE_LINE_SIZE`

`64`

### `VX_CFG_DCACHE_SECTOR_SIZE`

`64`

### `VX_CFG_DCACHE_WORD_SIZE`

`32`

### `VX_CFG_DCACHE_WRITEBACK`

`0`

### `VX_CFG_DCACHE_BANK_HASH`

`1`

### `VX_CFG_EXT_F_ENABLE`

`true`

### `VX_CFG_EXT_D_ENABLE`

`true`

### `VX_CFG_EXT_DXA_ENABLE`

`false`

### `VX_CFG_EXT_RTU_ENABLE`

`true`

### `VX_CFG_EXT_RASTER_ENABLE`

`true`

### `VX_CFG_EXT_OM_ENABLE`

`true`

### `VX_CFG_EXT_LDST_WIDE_ENABLE`

`false`

### `VX_CFG_EXT_LDST_MATRIX_ENABLE`

`true`

### `VX_CFG_TCU_TYPE`

`TFR`

### `VX_CFG_TCU_PE_RATIO`

`1`

### `VX_CFG_TCU_FP16_ENABLE`

`true`

### `VX_CFG_TCU_FP8_ENABLE`

`false`

### `VX_CFG_TCU_FP4_ENABLE`

`true`

### `VX_CFG_TCU_MX_ENABLE`

`true`

### `VX_CFG_TCU_MXFP4_ENABLE`

`true`

### `VX_CFG_TCU_NVFP4_ENABLE`

`true`

### `VX_CFG_TCU_DSM_ENABLE`

`true`

### `VX_CFG_TCU_WGMMA_ENABLE`

`false`

### `VX_CFG_DCACHE_LATENCY`

`6`

### `VX_CFG_DCACHE_MSHR_SIZE`

`32` entries per bank.

### `VX_CFG_DCACHE_REPL_POLICY`

`1`

### `VX_CFG_ICACHE_LATENCY`

`2`

### `VX_CFG_L1_LINK_LATENCY`

`0`

### `VX_CFG_L2_TLB_LATENCY`

`4`

## `chip`

### `VX_CFG_NUM_CLUSTERS`

`1`

### `VX_CFG_NUM_CORES`

`2`

### `VX_CFG_L2_ENABLE`

`false`

### `VX_CFG_L2_SIZE`

`1048576` (1 MiB, inactive)

### `VX_CFG_L2_NUM_WAYS`

`8` (inactive)

### `VX_CFG_L2_NUM_BANKS`

`1` (derived default, inactive)

### `VX_CFG_CP_LLC_CLIENT`

`1` (default, routes command-processor memory traffic through L3)

### `VX_CFG_L2_LINK_LATENCY`

`60` core cycles per direction. This adds `120` cycles to the round trip on the path to the shared L3.

### `VX_CFG_L2_MSHR_SIZE`

`16` (inactive)

### `VX_CFG_SOCKET_SIZE`

`2`

### `VX_CFG_NUM_ICACHES`

`2`

### `VX_CFG_NUM_DCACHES`

`2`

### `VX_CFG_MEM_BLOCK_SIZE`

`64`

### `VX_CFG_PTW_NUM_WALKERS`

`4`

### `VX_CFG_L3_ENABLE`

`true`

### `VX_CFG_L3_SIZE`

`4194304`

### `VX_CFG_L3_NUM_BANKS`

`8`

### `VX_CFG_L3_LINE_SIZE`

`128`

### `VX_CFG_L3_SECTOR_SIZE`

`64`

### `VX_CFG_L3_NUM_WAYS`

`8`

### `VX_CFG_L3_MSHR_SIZE`

`32` entries per bank.

### `VX_CFG_L3_LATENCY`

`5` core cycles.

### `VX_CFG_L3_REPL_POLICY`

`1`

### `VX_CFG_L3_WRITEBACK`

`1`

### `VX_CFG_L2_LATENCY`

`5` core cycles (inactive).

## `platform`

### `VX_CFG_PLATFORM_MEMORY_NUM_BANKS`

`16`

### `VX_CFG_PLATFORM_CLOCK_RATE`

`400`

### `VX_CFG_PLATFORM_MEMORY_PEAK_BW`

`204800`

### `VX_CFG_PLATFORM_MEMORY_TYPE`

`LPDDR5`

### `VX_CFG_PLATFORM_MEMORY_DATA_RATE`

`6400`

### `VX_CFG_PLATFORM_MEMORY_LATENCY`

`0` (default, additional core cycles)

### `VX_CFG_PLATFORM_MEMORY_QUEUE_SIZE`

`0` (default, unbounded)

### `VX_CFG_PLATFORM_MEMORY_DATA_SIZE`

`64`

## `reference`

### `fp32_lanes`

`256`

### `dram_bandwidth_gbs`

`204.8`

### `l1_hit_cycles`

—

### `l2_hit_cycles`

—

### `dram_cycles`

—

### `clock_mhz`

`400`

## `sources`

Shared settings reuse wording from the [Vortex A100 profile](https://github.com/vortexgpgpu/vortex/blob/d6e0c68bd846d1bb7f79bd3139fdf44e7473cb82/profiles/a100.json) under the [Apache License 2.0](https://github.com/vortexgpgpu/vortex/blob/d6e0c68bd846d1bb7f79bd3139fdf44e7473cb82/LICENSE). Hardware citations and shared-memory carve-out details in that wording refer to the A100. The Orin profile specifies a 192 KiB write-through D-cache and 164 KiB of shared memory per simulated core. Orin values come from the [tuned profile](https://github.com/jaeyeong-seo/Jetson_Orin/blob/d28d0b8f9d6511d2b50d3057e32bd6d22aefe0d4/profiles/jetson_orin_v3.json) and the [Vortex defaults](https://github.com/jaeyeong-seo/Jetson_Orin/blob/d28d0b8f9d6511d2b50d3057e32bd6d22aefe0d4/VX_config.toml).

### `NUM_CORES, NUM_WARPS, NUM_THREADS, ISSUE_WIDTH`

Two simulated cores, each with four issue slices, twelve resident warps per slice, and 32 threads per warp.

### `FDIV_PE_RATIO, FSQRT_PE_RATIO, FCVT_PE_RATIO`

All three ratios resolve to `1` from the Vortex defaults. The profile provisions 32 FP32 FPU lanes per FPU block.

### `DCACHE_NUM_BANKS`

128 B per clock of L1 data per SM (A100 whitepaper): 4 banks of the 32 B dcache word. The default (one bank per LSU request channel) gives 8, twice the part

### `DCACHE_SIZE`

192 KB combined L1/shared per SM (whitepaper): 6 ways over power-of-two sets

### `L2_SIZE, L2_NUM_WAYS, L2_NUM_BANKS`

The L2 is bypassed. The shared write-back L3 is the last-level cache and has 4 MiB, 8 ways, and 8 banks.

### `PLATFORM_MEMORY_TYPE, PLATFORM_MEMORY_NUM_BANKS, PLATFORM_MEMORY_DATA_RATE`

LPDDR5-6400 with 16 modeled x16 channels gives a 256-bit interface and a theoretical 204.8 GB/s. Ramulator supplies the device timings through its `LPDDR5_6400` preset.

### `PLATFORM_CLOCK_RATE, PLATFORM_MEMORY_PEAK_BW`

The SimX core clock is 400 MHz and the modeled DRAM peak bandwidth is 204.8 GB/s.

### `FETCH_WIDTH`

4 SM processing blocks, each with its own warp scheduler, dispatch unit and L0 instruction cache (NVIDIA A100 Tensor Core GPU Architecture whitepaper)

### `CP_LLC_CLIENT`

Host copies reach device memory through the shared L3, which is the model's last-level cache.

### `LMEM_NUM_BANKS`

128 B per clock per SM: 32 banks of 4 B on the part (CUDA C++ Programming Guide, shared memory). Vortex banks are XLEN wide (8 B), so 16 banks carry the same bytes per clock; lanes reading one 8 B word share its bank access, so a stride-1 FP32 warp read is conflict-free as on the part

### `VM_ENABLE, EXT_A_ENABLE, EXT_ZACAS_ENABLE, EXT_ZFHMIN_ENABLE, EXT_TFU_ENABLE`

Every NVIDIA GPU since Pascal has a demand-paged MMU (unified memory), global and shared-memory atomics with a native compare-and-swap (atomicCAS), FP16 storage and conversion, and per-partition special-function units for the transcendentals (TFU)

### `EXT_TCU_ENABLE, TCU_*, EXT_DXA_ENABLE, EXT_RTU_ENABLE`

The profiles share the A100 baseline of FP16, TF32, INT8, and INT4 with 2:4 structured sparsity. The Orin profile also enables FP4, MX, MXFP4, NVFP4, DSM, and the ray-tracing extension. DXA is disabled.

### `xlen`

64-bit machine: 64-bit pointers and FP64 (the D extension follows XLEN=64), with a 48-bit device address space against NVIDIA's 49-bit virtual addresses; configure --profile picks a build64 tree and a build32 tree rejects the profile

### `NUM_BARRIERS`

16 named CTA barriers (bar.sync 0-15, PTX ISA) on every NVIDIA GPU

### `EXT_TEX_ENABLE`

Texture units in every SM

### `EXT_RASTER_ENABLE, EXT_OM_ENABLE`

The Orin profile enables rasterization and output merger extensions.

### `NUM_TFU_LANES`

16 special-function results per clock per SM (4 SFUs in each of the 4 processing blocks) for the reciprocal, reciprocal square root, log2, exp2, sine and cosine (CUDA C++ Programming Guide, arithmetic instruction throughput, compute capability 8.0)

### `NUM_ALU_LANES, NUM_FPU_LANES, NUM_LSU_LANES`

Each of the four issue slices has 16 ALU lanes, 32 FPU lanes, and 8 LSU lanes. Eight LSU lanes service a 32-thread warp over four cycles. The TCU stays full-warp (NUM_TCU_LANES == NUM_THREADS).

### `FMA64_PE_RATIO`

The default ratio of `1` provisions one FP64 FMA processing element per FPU lane.

### `LMEM_SIZE, LMEM_LOG_SIZE, DCACHE_SIZE`

164 KB maximum shared memory per SM (CUDA Programming Guide, compute capability 8.0) in a 256 KB window. DCACHE_SIZE is the whole 192 KB L1/shared pool: the driver gives a kernel the L1 its shared-memory use leaves

### `reference`

The FP32 lane count is computed as 2 cores × 4 FPU blocks × 32 lanes. DRAM bandwidth is the theoretical profile peak. The dash marks timing references absent from the Orin JSON.

### `PLATFORM_MEMORY_QUEUE_SIZE`

The Vortex default of `0` makes the SimX request queue unbounded.

### `L2_LINK_LATENCY`

The link inserts 60 core cycles in each direction at the socket-to-L2 interface. With the L2 cache bypassed, requests continue to the shared L3. The link delay adds 120 cycles to a round trip and the L3 pipeline adds its own delay.

### `PLATFORM_MEMORY_LATENCY`

The default adds zero fixed SimX core cycles on top of the LPDDR5 timing modeled by Ramulator.

### `L2_MSHR_SIZE`

The L2 MSHR setting is inactive because the L2 cache is bypassed. The active last-level cache is L3, with 32 MSHR entries per bank.

### `DCACHE_MSHR_SIZE, FPU_QUEUE_SIZE`

The tuned profile sets 32 D-cache MSHR entries per bank and a depth of 8 for each FPU dispatch queue.

### `L3_MSHR_SIZE, L3_LATENCY`

The active write-back L3 has 32 MSHR entries per bank and a five-cycle cache pipeline.

### `PTW_NUM_WALKERS`

The model configures four page-table walkers.
