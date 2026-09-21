Roto
====

This is the FastNetMon Inc maintained fork of NLnet Labs Roto.
Netom uses the `v0.7.1-fnm2` release line; `main` tracks newer compiler development.

Roto is an embedded scripting language for Rust applications that is fast, safe
and easy to use.

The language is primarily used by [Netom], the composable, programmable
routing BGP engine. It is made to integrate especially well with Netom, so
that writing filters is as simple as possible. In addition, Roto can be easily
embedded into any Rust application for general purpose scripting.

Read more about it in the [manual].

## Example

```roto
# A function that returns true if an IP address is equal to 0.0.0.0
fn is_zero(x: IpAddr) -> bool {
    x == 0.0.0.0
}

# A filtermap that only accepts IP addresses of 0.0.0.0
filtermap main(x: IpAddr) {
    if is_zero(x) {
        accept
    } else {
        reject
    }
}
```

More examples can be found in the `examples` folder in this repository. They
can be run with

```sh
cargo run --example <example name>
```

## Features

- Roto can be **embedded** into any Rust application. Rust types and functions
  can be registered for use in Roto.
- Roto is **strongly and statically-typed**, ensuring that type errors are
  caught at compile-time. This does not mean that the user has to specify types
  everywhere, most types can be inferred by the Roto compiler. When the compiler
  detects a mistake in your script, it will emit a friendly message.
- Scripts are **JIT compiled** to machine code with [cranelift] before they are
  executed. This means that they run quickly and introduce minimal latency into
  your system.
- Roto scripts are **hot-reloadable**. The host application can recompile
  scripts at any time.

## Limitations

These limitations are fundamental to the design of Roto. They stem from the
fact that Roto is a scripting language and that Rust's reflection system is
limited.

- All registered Rust types must implement `Clone` or `Copy`. Rust types that
  don't implement these traits should be wrapped in an `Rc` or `Arc`. The reason
  for this limitation is that Roto does not have references and freely clones
  values.
- It is not possible to register types that are not concrete. For example,
  `Vec<u32>` is possible, but `Vec<T>` is not. We plan to support registering
  generic via some form of type erasure.
- The parameter and return types of functions exported to the host application
  must have a `'static` lifetime.

## Pending features

Some limitations are only present because we haven't come around to
implementing them yet. Most limitations can be found in the issue tracker, but
we've summarized some important missing features here.

- It's not yet possible to write generic functions.
- Functions are not yet first-class, meaning that they cannot be passed around
  as values.
- Roto does not have maps/dictionaries yet.

## Memory safety

Roto fundamentally relies on unsafe code, after all, we are generating machine
code at runtime. However, we treat every unsoundness stemming from use of Roto
with safe Rust as a bug of high priority. Please report any issues you find to
the [GitHub repository].

The test suite can also be run under Valgrind to check common use cases.

## Security considerations

If you allow users to submit **untrusted** Roto scripts to your application,
you need to be aware that malicious (or erroneous) Roto scripts can do the
following:

- crash your process by running out of memory with infinite recursion,
- loop indefinitely with a `while` loop, or
- be so big that compiling it will slow down your application.

Therefore, we make the following recommendations:

- Impose a maximum size on scripts.
- Compile and run the untrusted script in a separate process with a timeout and
  proper handling of unexpected crashes of that process.

Finally, Roto scripts have access to all functions you provide and are therefore
as contained as you want them to be. Be careful not to expose information or
functionality that compromises the security of your application.

## Learn more

- To learn how to use and embed Roto, you can read the [manual].
- Published upstream API docs are available on [docs.rs]; use `cargo doc --open` for this fork.
- If you have questions, you can ask them on the [issue tracker].
- Some examples are available in the `examples/` folder of the Roto repository.

## Contributing

If you have comments, proposed changes, or would like to contribute,
please open an issue on the [issue tracker]. In particular, if you
would like to use the crate but it is missing functionality for your use
case, we would love to hear from you!

See [CONTRIBUTING.md] for more information.

## License

Roto is distributed under the terms of the BSD-3-clause license.
See LICENSE for details.

[cranelift]: https://cranelift.dev
[Netom]: https://github.com/FastNetMon/netom
[GitHub repository]: https://github.com/FastNetMon/roto
[Manual]: docs/README.md
[crate]: https://crates.io/crates/roto
[docs.rs]: https://docs.rs/roto
[issue tracker]: https://github.com/FastNetMon/roto/issues
[CONTRIBUTING.md]: ./CONTRIBUTING.md
