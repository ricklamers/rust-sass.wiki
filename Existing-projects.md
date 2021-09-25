Welcome to the rust-sass wiki!

This is an overview of existing projects that compile Sass to CSS in Rust:

https://github.com/kaj/rsass \
https://github.com/connorskees/grass

The official implementation is Dart Sass: https://github.com/sass/dart-sass \
The deprecated official implementation is LibSass: https://github.com/sass/libsass

To compare performance of these implementation I ran a simple benchmark (note, I compiled the Rust projects with --release): compile Bootstrap (v5.1.1 - 60d3eb34f8a1aabe5d2a2308bb841f30cf16c9c4).

| Compiler                             | Time                                          |
|--------------------------------------|-----------------------------------------------|
| Dart Sass (compiled, bundled Dart VM)| 0m0.230s                                      |
| Dart Sass                            | 0m1.307s                                      |
| LibSass                              | 0m0.543s                                      |
| grass                                | 0m0.814s                                      |
| rsass                                | Error: Undefined variable: "$variable-prefix" |