Welcome to the rust-sass wiki!

This is an overview of existing projects that compile Sass to CSS in Rust:

https://github.com/kaj/rsass \
https://github.com/connorskees/grass

The official implementation is Dart Sass: https://github.com/sass/dart-sass \
The deprecated official implementation is LibSass: https://github.com/sass/libsass

To compare performance of these implementations I ran a simple benchmark (note, I compiled the Rust projects with --release): compile Bootstrap ([v5.1.1](https://github.com/twbs/bootstrap/commit/0d81d3cbc14dfcdca8a868e3f25189a4f1ab273c)).

| Compiler                             | Time                                          |
|--------------------------------------|-----------------------------------------------|
| Dart Sass (compiled, bundled Dart VM)| 0m0.230s                                      |
| Dart Sass                            | 0m1.307s                                      |
| LibSass                              | 0m0.543s                                      |
| grass                                | 0m0.814s                                      |
| rsass                                | Error: Undefined variable: "$variable-prefix" |