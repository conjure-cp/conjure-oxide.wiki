# Why benchmark?
Benchmarking is an essential part of any coding project, especially when it is performance-oriented. While it can be a little daunting when first getting started, this guide aims to show that benchmarking can be integrated into conjure-oxide and its workflows with a little work. 

# ``criterion``
By far, the most popular benchmarking tool currently available for ``Rust`` is the ``criterion`` [crate](https://bheisler.github.io/criterion.rs/book/). Based off the ``Haskell`` library of the same name, it is a statistics-based tool which aims to measure _wall-clock time_ for individual functions. To get started on ``criterion`` benching in a rust project ``my_project``, you first need to make a directory called ``benches``, which ``Rust`` will recognise as holding all benchmarking files. Let's now make a benchmark called ``my_bench.rs`` inside of ``my_project/benches``

We now add the following changes to the crate's ``cargo.toml`` file 
```rust 
[dev-dependencies]
criterion = "0.3"

[[bench]]
name = "my_bench"
harness = false
```

Suppose that we now want to create function to benchmark the addition of two numbers (which, as expected should be very fast!). We add the following to ``my_bench``. 
```rust
use criterion::{Criterion, black_box, criterion_group, criterion_main};

pub fn add(x: u64, y: u64) -> u64 {
    x + y
}

pub fn criterion_benchmark(c: &mut Criterion) {
    c.bench_function("add 20 + 20", |b| {
        b.iter(|| add(black_box(20), black_box(20)))
    });
}

criterion_group!(benches, criterion_benchmark);
criterion_main!(benches);
```
The ``.bench_function`` method creates an instance of a benchmark. Then the ``.iter`` method tells Criterion to repeatedly execute the provided closure. Finally, black_box is used to prevent the compiler from optimising away the code being benchmarked. To run the benchmark simply run ``cargo bench``. Among other things, your terminal should show something alone the lines of:
<img width="1322" alt="image" src="https://github.com/user-attachments/assets/53565407-11fc-43b0-afe1-2e3b582d41c5" />
Which shows the average wall-clock time, as well as providing some information on outliers and performance against previous benchmarks. For the full details, see ``\target\criterion``. The ``.html`` reports are especially good. 

``criterion`` is usually the right tool for most benchmarks, althought there are issues. Due to the statistics-driven ethos of ``criterion``, there is currently no one-shot support, with 10 samples being the minimum number of samples for a benchmark. Wall-clock time also gives little insight into where things are slowing in your code, and will not catch things like poor memory locality. Even more crucially, however, is how ``criterion`` performs in CI pipelines. The developer’s themselves say the following: 

_”You probably shouldn’t (or, if you do, don’t rely on the results). The virtualization used by_
_Cloud-CI providers like Travis-CI and Github Actions introduces a great deal of noise into the_
_benchmarking process, and Criterion.rs’ statistical analysis can only do so much to mitigate_
_that. This can result in the appearance of large changes in the measured performance even_
_if the actual performance of the code is not changing."_

As such, we need some other metric apart from wall-clock time to use in order to still run benchmarks in a CI pipeline. This is where the ``iai-callgrind`` crate comes in. 

# ``iai-callgrind``
Iai-Callgrind is a benchmarking framework which uses [Valgrind's Callgrind](https://valgrind.org/docs/manual/cl-manual.html) and other to provide extremely accurate and consistent measurements of Rust code. It does **not** provide information on wall-clock time, instead focussing on metrics like instruction count and memory hit rates. It is important to note that this will only run on ``linux``, due to the valgrind dependancy. Let us create a benchmark called ``iai-bench`` in the ``benches`` folder. We add the following to ``cargo.toml``
```rust
[profile.bench]
debug = true

[dev-dependencies]
iai-callgrind = "0.14.0"
criterion = "0.3"

[[bench]]
name = "iai-bench"
harness = false
```
To get the benchmarking runner, we can quickly compile from source with ``cargo install --version 0.14.0 iai-callgrind-runner``. To benchmark ``add`` using ``iai-callgrind`` we add the following to ``benches/iai-bench.rs``. 

```rust
use iai_callgrind::{main, library_benchmark_group, library_benchmark};
use std::hint::black_box;

fn add(x: u64, y:u64) -> u64 {
   x+y
}

#[library_benchmark]
#[bench::name(20,20)]
fn bench_add(x: u64,y:u64) -> u64 {
    black_box(add(x,y))
}

library_benchmark_group!(
    name = bench_fibonacci_group;
    benchmarks = bench_add
);

main!(library_benchmark_groups = bench_fibonacci_group);
```
And again run using ``cargo bench``. To specify only running this benchmark we can instead do ``cargo bench --bench iai-bench``. Upon running, you should see something like the following. 

![image](https://github.com/user-attachments/assets/8db29f54-0558-435e-a8ae-844bbfd3f312)
As you can see, ``iai`` is lightweight, fast and can provide some really accurate statistics on instruction count and memory hits. This makes ``iai`` perfect for benching in CI workflows!
# Workflows
 

