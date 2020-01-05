Welcome to the libpt3 wiki!

## Benchmarks

Results so far (use `benchmark.cmd 2>results.txt`):

```
shiru, pt3 reader, is_ts: 0, frames: 5376, loop: 384
0.011000 seconds
zxssk, pt3 reader, is_ts: 0, frames: 5376, loop: 0
0.011000 seconds
shiru, ay render, frames: 5376, writing wav...
0.173000 seconds
ayemu, ay render, frames: 5376, writing wav...
0.277000 seconds
```

Shiru player is far from accurate but it's 40% faster (!)

Looks like Shiru uses 16 volume leves instead of 32, that might speed up the mixing.

Figures that unrolled loops in Shuru player greatly reduce the mixing time. E.g. the same Shiru player with loops for channels is about as slow as ayemu. Separate mixing routines increase the time as well. so maybe do everything in a single loop.

## TODO

* ~~100% match AY register data for all the pt3 parsers~~
* fix envelope generation in the shiru ay rendering code
* move mixer code out of the ChipTacts_per_outcount loop
* optimize for mono output (don't need stereo mixer for mono)

## References

* https://github.com/joric/ts80player
