# AVX-Based Timing Side Channel — ASLR Detection (Concise)

**Author:** Byte Reaper

## Description

 script that demonstrates ASLR detection using an AVX memory load + `RDTSCP` timing and optional SIGSEGV detection.

## Requirements :

* Linux x86\_64
* GCC with `-mavx2`
* CPU that supports AVX2 and RDTSCP

## Build :

```
gcc -mavx2 -O2 file.c -o AVX-Side-Channel
./AVX-Side-Channel
```

## Quick output (examples)

* Fast access → `ASLR not detected`
* Slow access or SIGSEGV → `ASLR detected`

## Notes

* `D_C` is a default threshold — **calibrate** per machine for reliable results.


## License :

MIT
