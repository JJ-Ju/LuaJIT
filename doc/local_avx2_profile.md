## Local Benchmark And Profiling Notes

Repository:
- branch: `avx2_profile`
- baseline commit reviewed: `659a61693aa3b87661864ad0f12eee14c865cd7f`

Host used for this run:
- OS: Linux on WSL2
- CPU: AMD Ryzen 9 9950X3D 16-Core Processor
- architecture: `x86_64`

Scope:
- small static review for low-risk performance opportunities
- local microbenchmarks
- LuaJIT built-in profiler (`-jp`)
- no `perf` or hardware-counter profiling in this environment

## Implemented Changes

1. `src/lj_str.c`
- `lj_str_haspattern()` now uses a direct `switch` over pattern-special characters instead of punctuation filtering plus `strchr()`.

2. `src/Makefile`
- added opt-in native build tuning:
  - `make LUAJIT_ENABLE_NATIVE=1`
- added opt-in AVX2 build tuning:
  - `make LUAJIT_ENABLE_AVX2=1`

Important limitation:
- these compiler flags affect the C side of LuaJIT and JIT machinery support code
- they do not make LuaJIT emit AVX2 traces by themselves

## Pre-Profiling Candidates

Before profiling, the most credible low-risk targets were:

1. Build-target tuning
- `-march` and `-mtune` for local or platform-specific builds

2. Pattern classification
- `lj_str_haspattern()` is part of the fixed-string fast-path decision

3. Embedding-side string-key churn
- repeated `lua_getfield` / `lua_setfield` / related helpers still merit a separate embedding benchmark

Not considered low-hanging:
- deeper x86 backend/codegen TODOs

## Benchmark Method

Timing:
- `/usr/bin/time -f '%e'`
- 3 runs per case
- average/min/max wall-clock seconds

Profiling:
- local `LUA_PATH='./src/?.lua;./src/?/?.lua;;'`
- LuaJIT profiler via `-jp=vlm1,<output>`

Workloads used:
1. `numeric_loop`
- tight arithmetic loop

2. `table_access`
- repeated indexed reads from a prebuilt Lua table

3. `string_find_fixed`
- repeated `string.find(..., true)` fixed-string search

4. `string_find_pattern`
- repeated Lua pattern search

5. `string_alloc`
- repeated transient string construction and retention

## Baseline Results

| Benchmark | Scale | JIT On Avg (s) | JIT Off Avg (s) | Approx Speedup |
| --- | ---: | ---: | ---: | ---: |
| `numeric_loop` | 10 | 0.983333 | 4.563333 | 4.64x |
| `table_access` | 10 | 0.383333 | 6.573333 | 17.15x |
| `string_find_fixed` | 100 | 0.460000 | 13.416667 | 29.17x |
| `string_find_pattern` | 20 | 2.320000 | 2.283333 | 0.98x |
| `string_alloc` | 20 | 5.340000 | 5.750000 | 1.08x |

Baseline profile highlights:
- `numeric_loop`: 100% compiled
- `table_access`: 100% compiled
- `string_find_fixed`: 100% compiled at Lua level
- `string_find_pattern`: mostly C-side work, some compiled, some interpreted
- `string_alloc`: mostly compiled plus visible GC cost

## Native-Tuned Results

Build:
```bash
make clean
make -j4 LUAJIT_ENABLE_NATIVE=1
```

| Benchmark | Scale | JIT On Avg (s) | JIT Off Avg (s) | Approx Speedup |
| --- | ---: | ---: | ---: | ---: |
| `numeric_loop` | 10 | 1.003333 | 4.483333 | 4.47x |
| `table_access` | 10 | 0.370000 | 6.166667 | 16.67x |
| `string_find_fixed` | 100 | 0.443333 | 12.553333 | 28.32x |
| `string_find_pattern` | 20 | 2.003333 | 2.003333 | 1.00x |
| `string_alloc` | 20 | 5.186667 | 5.096667 | 0.98x |

Interpretation:
- generally positive on table/string-heavy cases
- slight numeric-loop regression in the JIT-on case
- likely a modest binary-shape/codegen effect, not a major architectural change

## AVX2 Results

Build:
```bash
make clean
make -j4 LUAJIT_ENABLE_AVX2=1
```

| Benchmark | Scale | JIT On Avg (s) | JIT Off Avg (s) | Approx Speedup |
| --- | ---: | ---: | ---: | ---: |
| `numeric_loop` | 10 | 0.980000 | 4.523333 | 4.62x |
| `table_access` | 10 | 0.370000 | 6.050000 | 16.35x |
| `string_find_fixed` | 100 | 0.430000 | 12.513333 | 29.10x |
| `string_find_pattern` | 20 | 1.930000 | 1.853333 | 0.96x |
| `string_alloc` | 20 | 4.706667 | 5.076667 | 1.08x |

AVX2 profile highlights:
- `string_find_fixed`: still 100% compiled at Lua level
- `string_find_pattern`: still mostly C-side work
- `string_alloc`: still compiled plus GC pressure

## Comparison

| Benchmark | Baseline JIT On (s) | Native JIT On (s) | AVX2 JIT On (s) | Baseline JIT Off (s) | Native JIT Off (s) | AVX2 JIT Off (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `numeric_loop` | 0.983333 | 1.003333 | 0.980000 | 4.563333 | 4.483333 | 4.523333 |
| `table_access` | 0.383333 | 0.370000 | 0.370000 | 6.573333 | 6.166667 | 6.050000 |
| `string_find_fixed` | 0.460000 | 0.443333 | 0.430000 | 13.416667 | 12.553333 | 12.513333 |
| `string_find_pattern` | 2.320000 | 2.003333 | 1.930000 | 2.283333 | 2.003333 | 1.853333 |
| `string_alloc` | 5.340000 | 5.186667 | 4.706667 | 5.750000 | 5.096667 | 5.076667 |

## Conclusions

1. The `lj_str_haspattern()` cleanup is cheap and reasonable to keep.

2. The optional build flags are worth keeping for local or platform-specific builds.
- `LUAJIT_ENABLE_NATIVE=1`
- `LUAJIT_ENABLE_AVX2=1`

3. AVX2 and native tuning help the C side and surrounding runtime support more than they change fundamental JIT behavior.

4. Pattern-heavy search remains largely C-side work.
- do not expect huge gains there without deeper changes

5. Allocation-heavy string churn remains GC-sensitive.
- usage patterns in embedding code will matter more than small compiler-flag wins

6. The unmeasured remaining item is embedding overhead.
- repeated `lua_getfield` / `lua_setfield` style access from engine code should be benchmarked separately

## Suggested Next Work

1. Add an embedding benchmark for:
- `lua_getfield`
- `lua_setfield`
- cached versus uncached string keys

2. Add a native-binding benchmark for:
- Lua calling engine functions
- engine calling Lua callbacks

3. Re-run on target platforms if this fork is going to carry platform-specific build options long-term.
