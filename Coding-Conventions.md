# Crius Coding Conventions

## [rustfmt][1]
Code in Crius should follow the conventions enforced by [`rustfmt`][1]

Follow the installation/usage instructions from [`rustfmt`][1]'s README and execute `cargo fmt` on all source code before submitting pull request.

[1]: https://github.com/rust-lang/rustfmt

## [clippy]()
`clippy` is a linter that gives suggestions on your code about:
* style
* correctness
* complexity
* performance

As better described in `clippy`'s README on github:
> # clippy
> A collection of lints to catch common mistakes and improve your Rust code.

It is highly recommended that you run `clippy` on your code before submitting a pull request.