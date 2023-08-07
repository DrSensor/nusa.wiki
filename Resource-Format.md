# JavaScript

## class
Ok

## named export
WIP


# WebAssembly

## Rust
WIP

## C++
WNYS

## Nim
WNYS

## TinyGo
WNYS

## Swift
TODO: How to use swift-wasm without standard library (no WASI)

## Java
either via JWebAssembly (preferred) or TeaVM

## Kotlin
Note: Kotlin WASM still experimental

## .NET
I can't find a docs on how to produce pure wasm binary without extra js file ☹️


# Foreign Script

## Lua
via [Wasmoon](https://github.com/ceifa/wasmoon)

## MicroPython
TODO: modify the [wasm port](https://github.com/micropython/micropython/tree/master/ports/webassembly)


# JSON

## plain/flat object
- [ ] integrate with microdata model

## array of object
- [ ] integrate with table

## object of array
- [ ] integrate with table


# CSV
- [ ] integrate with table


# Parquet
- [ ] integrate with table

Hint: Perform **zero-alloc** decompression into `./core/wasm/` memory format using [this](https://jorgecarleitao.github.io/parquet2/) crate (or others)