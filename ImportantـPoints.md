# Rust Learning Notes

A personal checklist of Rust topics to review, practice, and
investigate.

## Traits and Generics

-   [ ] Strengthen my understanding of **trait bounds**; this is one of
    my weakest areas.
-   [ ] Learn how to convert a value into a **trait object** in Rust.
-   [ ] Understand how traits can depend on other traits (supertraits).
-   [ ] Study **operator overloading** in Rust.

## Ownership, Types, and Methods

-   [ ] Review object validation.
-   [ ] Review data usage and handling.
-   [ ] Understand move operations when passing values into methods.
-   [ ] Learn how to implement the `to_owned()` method.
-   [ ] Learn how to retrieve the index of an element in a `Vec`.

## Closures and Collections

-   [ ] Review closure syntax and usage.
-   [ ] Study collection methods, especially methods that accept
    closures.
-   [ ] Focus on these collections and data structures:
    -   [ ] `HashMap`
    -   [ ] `HashSet`
    -   [ ] `BTreeMap` / `BTreeSet` (and clarify whether "HashTree"
        refers to a different data structure)
    -   [ ] `Vec`

## Tools and Ecosystem

-   [ ] Learn the basics of Redis.
-   [ ] Understand what `extern crate` means and when it is used.
-   [ ] Learn how to use `fd` to find files and directories on Linux.

## Compiler Warning to Investigate

I encountered the following warning related to the `#[must_use]`
attribute:

``` text
the `must_use` attribute cannot be used on trait methods in impl blocks
the `must_use` attribute can be applied to data types, foreign functions,
functions, inherent methods, provided trait methods, required trait methods,
and traits this was previously accepted by the compiler but is being
phased out; it will become a hard error in a future release!
`#[warn(unused_attributes)]` (part of `#[warn(unused)]`) on by default
```

-   [ ] Investigate why `#[must_use]` is not accepted on trait methods
    inside `impl` blocks.
-   [ ] Review the recommended way to apply `#[must_use]` when
    implementing a trait.
