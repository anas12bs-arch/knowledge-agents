---
title: "rust-lang/rust 1.101.0 released"
url: "https://github.com/rust-lang/rust/releases/tag/1.101.0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "rust"]
date: "2026-12-24T18:17:20Z"
metadata:
  repo: "rust-lang/rust"
  version: "1.101.0"
---

# rust-lang/rust 1.101.0 released

> Source: github-releases | Category: changelog | 2026-12-24T18:17:20Z

## rust-lang/rust — 1.101.0

<a id="1.101.0-Language"></a>

## Language

- [Stabilize the `#[optimize]` attribute](https://github.com/rust-lang/rust/pull/157273), which lets you hint the compiler to optimize an individual function for `size` or `speed`, or to reduce optimizations with `none` (similar to `-Copt-level=0`). The attribute also applies to closures defined inside the annotated function.
- [Allow unary operand types to be inferred later](https://github.com/rust-lang/rust/pull/159744)
- [Implement `Fn` traits for safe functions of any ABI](https://github.com/rust-lang/rust/pull/160186)
- [Stabilize the WebAssembly `wide-arithmetic` target feature](https://github.com/rust-lang/rust/pull/160877)
- [Guarantee that `extern "C"` and `extern "C-unwind"` functions are mutually ABI-compatible](https://github.com/rust-lang/rust/pull/161904)
- [Paths to associated types in type parameter defaults that are not fully qualified now get properly resolved](https://github.com/rust-lang/rust/pull/161998)
- [Add `let_underscore_drop_guard` lint.](https://github.com/rust-lang/rust/pull/164414) It lints against using `let _ = expr;` or `_ = expr` in order to ignore a `DropGuard`.

<a id="1.101.0-Compiler"></a>

## Compiler

- [Make inline attributes apply to the generated `poll` in async fn](https://github.com/rust-lang/rust/pull/149245)
- [Allow `#[inline(always)]` together with `#[target_feature(enable = "<feature>")]`](https://github.com/rust-lang/rust/pull/162460). This was previously a hard error due to soundness issues unearthed in LLVM. These issues have been fixed as of LLVM23, as such the feature is now available.
- [Stabilize `-Zembed-metadata` as `-Cembed-metadata`](https://github.com/rust-lang/rust/pull/163436). This flag can be used to reduce the disk size of generated .rlib files. Cargo might use it in the future to reduce the size of the build directory.
- [Retry linking without `--no-rosegment` if unsupported](https://github.com/rust-lang/rust/pull/166973)

<a id="1.101.0-Libraries"></a>

## Libraries

- [Guarantee that the alignment of `RawWakerVTable` is at least 8 bytes](https://github.com/rust-lang/rust/pull/158186)
- [`'static` lifetimes in `thread_local!` are now elided like in ordinary `static` variables](https://github.com/rust-lang/rust/pull/159564)
- [`Vec::into_boxed_slice`](https://doc.rust-lang.org/stable/std/vec/struct.Vec.html#method.into_boxed_slice) is now guaranteed to be in-place if `len() == capacity()`

<a id="1.101.0-Stabilized-APIs"></a>

## Stabilized APIs

- [`Result::into_ok`](https://doc.rust-lang.org/stable/std/result/enum.Result.html#method.into_ok)
- [`Result::into_err`](https://doc.rust-lang.org/stable/std/result/enum.Result.html#method.into_err)
- [`String::into_chars`](https://doc.rust-lang.org/stable/std/string/struct.String.html#method.into_chars)
- [`string::IntoChars`](https://doc.rust-lang.org/stable/std/string/struct.IntoChars.html)
- [`Vec::try_remove`](https://doc.rust-lang.org/stable/std/vec/struct.Vec.html#method.try_remove)
- [`vec::IntoIter`](https://doc.rust-lang.org/stable/std/vec/struct.IntoIter.html) is now explicitly nameable as a type with custom allocators
- [`vec::IntoIter::allocator`](https://doc.rust-lang.org/stable/std/vec/struct.IntoIter.html#method.allocator)
- [`<[T]>::split_once`](https://doc.rust-lang.org/stable/std/primitive.slice.html#method.split_once)
- [`<[T]>::rsplit_once`](https://doc.rust-lang.org/stable/std/primitive.slice.html#method.rsplit_once)
- [`<*const T>::try_cast_aligned`](https://doc.rust-lang.org/stable/std/primitive.pointer.html#method.try_cast_aligned)
- [`<*mut T>::try_cast_aligned`](https://doc.rust-lang.org/stable/std/primitive.pointer.html#method.try_cast_aligned-1)
- [`NonNull::try_cast_aligned`](https://doc.rust-lang.org/stable/std/ptr/struct.NonNull.html#method.try_cast_aligned)
- [`<*const T>::cast_slice`](https://doc.rust-lang.org/stable/std/primitive.pointer.html#method.cast_slice)
- [`<*mut T>::cast_slice`](https://doc.rust-lang.org/stable/std/primitive.poin
