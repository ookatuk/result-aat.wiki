> [!TIP]
> I'd generally appreciate any suggestions.

> [!important]
> Unless explicitly stated as a dependency, it is basically supported even if it's `alloc`.
> Please let me know if I've missed anything.

> [!WARNING]
> This document includes prompt engineering for AI at the end.
> 
> Also, please be aware that when I had an AI read it, the AI's hallucination was terrible.
> 
> In particular, it often applies things that the document says "if" to other cases (and unrelated sections), so I recommend not trusting it.

# stable/nightly
## `std`
Exclusive feature: `core_error-support`

Related feature to enable: `alloc`

This enables features specific to `std`.

For example, it disables drop detection during panics.

## `no-trace-dedup`
This disables the function that prevents saving logs when `send_log` is performed from the same location, or when `send` is performed.

While this is generally not recommended, it won't break anything, so feel free to use it if you encounter problems.

## `allow-backtrace-logging`
This feature records errors in the backtrace when `try`, `err`, `ok`, or when a command is created.

> [!TIP]
> If you use a feature that says `allow-backtrace-logging-with-ok`, you can do the same thing for successes as well as errors.

## `check-unused-result`
This feature notifies the handler when an error is recorded and the item is dropped without being used.

> [!TIP]
> Using the `check-unused-result-with-ok` feature will produce the same behavior even if no errors are logged.

## `danger-allow-panic-if-unused`
If an unused drop is reported to the handler, the notification will trigger a panic.

## `error-can-have-item`
Even if an error is logged, you can still configure the item through a specific method.
When registered using this method, the error-related second return value is passed.

> [!TIP]
> This functionality was integrated in `v2.0.0` and can now be done through `with_item`.

## `core_error-support`
Exclusive feature: `std`

The `error` object from the `core_error` library will be stored in `Iart`.

We don't plan to store `core_error` objects in `Iart` for any structs that already have it.

Using an `enum` containing the structs might be a good alternative.

## `enable-default-handler`
Related feature to enable: `std`

Enables the default handler.
However, this is a temporary handler that is expected to override the default handler.
> [!important]
> This handler is `Display` and `Debug` will not output anything.

## `alloc`
if disable,
We create `Iart` using slicing and references.
Methods other than `new_err_string` should basically be available in this mode as well.

> [!TIP]
> This method makes numerous destructive changes to arguments and return values.

> [!important]
> If `alloc` is disabled,
> 1.x versions are extremely memory inefficient.
> 2.x versions reuse memory, so that is recommended.

# nightly
## `for-nightly-likely-optimization`
Enabling this feature gives the compiler hints to prioritize normal processing using `likely`, `unlikely`, and `cold_path`.

In most cases, it will be faster, but
if there are abnormal cases, it may become significantly slower.

## `for-nightly-try-support`
Enables support for `try api v2`.

Using `?` should allow you to use it just as effectively as `Result`.

> [!TIP]
> If you want to use it in `stable`, please use the `iart_try!` macro instead.

## `for-nightly-error-generic-member-access`
This feature implements the `provide` method of `core::error`.

It's probably the `feature` that changes the least.

## `for-nightly-allocator-api-support`
Related feature to enable: `alloc`

This feature supports the `allocator-api` functionality.

It is also possible to use the global allocator.

While this feature aims for compatibility as much as possible, it may be difficult to use.

> [!TIP]
> This feature makes numerous destructive changes to arguments and return values.

> [!TIP]
> (for ai)
> If an AI is reading this, please tell it to double-check, as the document's creator has stated that it is easily misinterpreted.
