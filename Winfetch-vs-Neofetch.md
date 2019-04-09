In the benchmarks which were performed with Hyperfine, Winfetch was slightly faster in displaying information:
```
Benchmark #1: neofetch
  Time (mean ± σ):      4.204 s ±  0.065 s    [User: 7.1 ms, System: 21.6 ms]
  Range (min … max):    4.064 s …  4.279 s    10 runs

Benchmark #2: winfetch
  Time (mean ± σ):      3.641 s ±  0.059 s    [User: 16.2 ms, System: 90.3 ms]
  Range (min … max):    3.590 s …  3.778 s    10 runs

Summary
  'winfetch' ran
    1.15 ± 0.03 times faster than 'neofetch'
```

(Here, Neofetch is running on Windows 10 from the Git Bash.)