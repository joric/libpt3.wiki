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
ayemul, ay render, frames: 5376, writing wav...
0.277000 seconds
```

Shiru player is far from accurate but it's 30% faster (!)

## TODO

* ~~Match AY register up to 100% matches for all the pt3 parsers~~
* fix envelope generation in the shiru ay rendering code
* move mixer code out of the ChipTacts_per_outcount loop
* optimize for mono output (don't need mixer there at all)

## References

* https://github.com/joric/ts80player
