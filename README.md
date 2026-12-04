# matrix-sdk-crypto-ffi: a malformed response is an error, not a panic

A small patch to matrix-rust-sdk's `bindings/matrix-sdk-crypto-ffi`. In
`OlmMachine::mark_request_as_sent`, a response body that does not parse as the response to its request
type ended in `.expect("Can't convert json string to response")`, so a homeserver's malformed answer
to a crypto request (for example `{}` to a `keys/upload`) panicked inside Rust. Through UniFFI the
panic reaches a client as an internal error (`rustPanic` in Swift) rather than as an error of the
function.

The patch returns it as an error instead. The function already returns `Result<(), CryptoStoreError>`.
The patch adds the variant `CryptoStoreError::InvalidResponse(String)`, placed last so the existing
variants keep their numbers in UniFFI, and replaces the `expect` with
`.map_err(|e| CryptoStoreError::InvalidResponse(e.to_string()))?`. Nothing is marked as sent on that
path, so the machine hands the request out again and a client can retry it.

- Made against the tag `matrix-sdk-0.19.1`. On 2026-12-04, upstream `main` still had the `expect`.
- No change to cryptography or to any other path. Changed files:
  - `bindings/matrix-sdk-crypto-ffi/src/error.rs`
  - `bindings/matrix-sdk-crypto-ffi/src/machine.rs`

## Apply

    git clone --depth 1 --branch matrix-sdk-0.19.1 https://github.com/matrix-org/matrix-rust-sdk
    cd matrix-rust-sdk
    git apply /path/to/matrix-sdk-crypto-ffi-response-error.patch

Then build `matrix-sdk-crypto-ffi` as usual. The new variant appears in the generated bindings.

## Why this is not a pull request upstream

We develop with AI: this patch was written by an AI agent (Anthropic's Claude) under our review.
matrix-rust-sdk's contribution guidelines (AI policy, items 4 and 6) do not accept contributions made
in an agent mode, nor pull request or issue text written with AI. So we publish the patch here
instead of submitting it. If the change is wanted upstream, it is best written there anew under the
project's own rules; this patch shows one way to do it.

## Status

Unmaintained: a patch for one tagged release, published as is. No issues, no pull requests, no
updates are planned.

## License

The patch changes matrix-rust-sdk, which is licensed under the Apache License 2.0, and is offered
under the same license (see LICENSE).
