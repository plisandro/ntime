# Benchmarks 

All figures below were collected on 16-core AMD Ryzen 9 5950X system with 64GB of DDR4 memory.

## Integration Test Benchmarks

Basic benchmark tests, intended to gauge performance progress across versions, launched with
`cargo bench --profile=release`. Note that, unless specified, methods serializing into
`std::io::Write` are benchmarked using `std::io::Empty`, which will yield better results
than real-world sinks.

### Version 1.1.0 (2026-12-01)

Support for in-memory timestamp serialization, and improved ovverall performance.

```
Timer precision: 20 ns
casting               fastest       │ slowest       │ median        │ mean          │ samples │ iters
├─ as_integer                       │               │               │               │         │
│  ├─ milliseconds    10.11 µs      │ 14.44 µs      │ 10.16 µs      │ 10.2 µs       │ 100     │ 100
│  │                  988.1 Mitem/s │ 692 Mitem/s   │ 983.3 Mitem/s │ 979.4 Mitem/s │         │
│  ├─ nanoseconds     9.109 µs      │ 13 µs         │ 9.109 µs      │ 9.161 µs      │ 100     │ 100
│  │                  1.097 Gitem/s │ 768.6 Mitem/s │ 1.097 Gitem/s │ 1.091 Gitem/s │         │
│  ╰─ seconds         8.869 µs      │ 13.45 µs      │ 9.039 µs      │ 9.07 µs       │ 100     │ 100
│                     1.127 Gitem/s │ 742.9 Mitem/s │ 1.106 Gitem/s │ 1.102 Gitem/s │         │
├─ to_string                        │               │               │               │         │
│  ├─ local           734.2 µs      │ 856.3 µs      │ 777.1 µs      │ 779.6 µs      │ 100     │ 100
│  │                  13.61 Mitem/s │ 11.67 Mitem/s │ 12.86 Mitem/s │ 12.82 Mitem/s │         │
│  ├─ nanoseconds     284.5 µs      │ 301.8 µs      │ 291.9 µs      │ 292 µs        │ 100     │ 100
│  │                  35.13 Mitem/s │ 33.12 Mitem/s │ 34.25 Mitem/s │ 34.23 Mitem/s │         │
│  ╰─ utc             259.6 µs      │ 284.5 µs      │ 269.2 µs      │ 269.5 µs      │ 100     │ 100
│                     38.5 Mitem/s  │ 35.14 Mitem/s │ 37.14 Mitem/s │ 37.09 Mitem/s │         │
╰─ write                            │               │               │               │         │
   ├─ io_empty                      │               │               │               │         │
   │  ├─ local        458.8 µs      │ 547.2 µs      │ 470.1 µs      │ 471.1 µs      │ 100     │ 100
   │  │               21.79 Mitem/s │ 18.27 Mitem/s │ 21.27 Mitem/s │ 21.22 Mitem/s │         │
   │  ├─ nanoseconds  79.37 µs      │ 98.44 µs      │ 79.61 µs      │ 80.68 µs      │ 100     │ 100
   │  │               125.9 Mitem/s │ 101.5 Mitem/s │ 125.5 Mitem/s │ 123.9 Mitem/s │         │
   │  ╰─ utc          35.42 µs      │ 41.91 µs      │ 35.43 µs      │ 35.68 µs      │ 100     │ 100
   │                  282.2 Mitem/s │ 238.5 Mitem/s │ 282.1 Mitem/s │ 280.1 Mitem/s │         │
   ╰─ mem_buffer                    │               │               │               │         │
      ├─ local        523.2 µs      │ 568.8 µs      │ 534.7 µs      │ 535.1 µs      │ 100     │ 100
      │               19.11 Mitem/s │ 17.57 Mitem/s │ 18.69 Mitem/s │ 18.68 Mitem/s │         │
      ├─ nanoseconds  143.9 µs      │ 208.9 µs      │ 150.2 µs      │ 151.2 µs      │ 100     │ 100
      │               69.45 Mitem/s │ 47.84 Mitem/s │ 66.54 Mitem/s │ 66.12 Mitem/s │         │
      ╰─ utc          101.3 µs      │ 108.1 µs      │ 102.8 µs      │ 103.2 µs      │ 100     │ 100
                      98.67 Mitem/s │ 92.44 Mitem/s │ 97.26 Mitem/s │ 96.86 Mitem/s │         │
```

### Version 1.0.0 (2026-11-22)

First major release. This version introduces a new highly optimized format serializer,
yielding a throughput boost of 1.31x to 7.03x _(!!!)_ depending on the `Format`, with
mean of ~3.72×.

```
Timer precision: 20 ns
casting               fastest       │ slowest       │ median        │ mean          │ samples │ iters
├─ as_integer                       │               │               │               │         │
│  ├─ milliseconds    12.19 µs      │ 21.71 µs      │ 12.19 µs      │ 12.29 µs      │ 100     │ 100
│  │                  819.6 Mitem/s │ 460.4 Mitem/s │ 819.6 Mitem/s │ 813.1 Mitem/s │         │
│  ├─ nanoseconds     10.16 µs      │ 23.52 µs      │ 10.21 µs      │ 10.47 µs      │ 100     │ 100
│  │                  983.3 Mitem/s │ 424.9 Mitem/s │ 978.4 Mitem/s │ 954.2 Mitem/s │         │
│  ╰─ seconds         8.949 µs      │ 14.78 µs      │ 9.054 µs      │ 10.01 µs      │ 100     │ 100
│                     1.117 Gitem/s │ 676.1 Mitem/s │ 1.104 Gitem/s │ 998.3 Mitem/s │         │
├─ to_string                        │               │               │               │         │
│  ├─ local           873.5 µs      │ 1.516 ms      │ 928.5 µs      │ 959.2 µs      │ 100     │ 100
│  │                  11.44 Mitem/s │ 6.593 Mitem/s │ 10.76 Mitem/s │ 10.42 Mitem/s │         │
│  ├─ nanoseconds     298.1 µs      │ 546.7 µs      │ 310.8 µs      │ 321.3 µs      │ 100     │ 100
│  │                  33.54 Mitem/s │ 18.28 Mitem/s │ 32.16 Mitem/s │ 31.12 Mitem/s │         │
│  ╰─ utc             376.4 µs      │ 559.9 µs      │ 402.3 µs      │ 420.1 µs      │ 100     │ 100
│                     26.56 Mitem/s │ 17.85 Mitem/s │ 24.85 Mitem/s │ 23.79 Mitem/s │         │
╰─ write                            │               │               │               │         │
   ├─ io_empty                      │               │               │               │         │
   │  ├─ local        588.4 µs      │ 1.131 ms      │ 605.9 µs      │ 633.3 µs      │ 100     │ 100
   │  │               16.99 Mitem/s │ 8.837 Mitem/s │ 16.5 Mitem/s  │ 15.78 Mitem/s │         │
   │  ├─ nanoseconds  126.7 µs      │ 195.9 µs      │ 131 µs        │ 140.9 µs      │ 100     │ 100
   │  │               78.9 Mitem/s  │ 51.04 Mitem/s │ 76.28 Mitem/s │ 70.94 Mitem/s │         │
   │  ╰─ utc          125.1 µs      │ 147 µs        │ 129.5 µs      │ 130.4 µs      │ 100     │ 100
   │                  79.87 Mitem/s │ 68.02 Mitem/s │ 77.19 Mitem/s │ 76.63 Mitem/s │         │
   ╰─ mem_buffer                    │               │               │               │         │
      ├─ local        630.7 µs      │ 1.128 ms      │ 643.5 µs      │ 671.3 µs      │ 100     │ 100
      │               15.85 Mitem/s │ 8.863 Mitem/s │ 15.53 Mitem/s │ 14.89 Mitem/s │         │
      ├─ nanoseconds  147.9 µs      │ 240.8 µs      │ 154.5 µs      │ 165.3 µs      │ 100     │ 100
      │               67.6 Mitem/s  │ 41.51 Mitem/s │ 64.68 Mitem/s │ 60.46 Mitem/s │         │
      ╰─ utc          178.1 µs      │ 272.2 µs      │ 181 µs        │ 189.9 µs      │ 100     │ 100
                      56.11 Mitem/s │ 36.73 Mitem/s │ 55.22 Mitem/s │ 52.65 Mitem/s │         │
```

## Older Releases

  * [Benchmarks for v0.x](benchmarks_v0.x.md).
