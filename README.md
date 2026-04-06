# Catch-All Email Verifier - Rust Library

[![crates.io](https://img.shields.io/crates/v/catch-all-email-verifier.svg)](https://crates.io/crates/catch-all-email-verifier)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/EnrowAPI/catch-all-email-verifier-rust)](https://github.com/EnrowAPI/catch-all-email-verifier-rust)
[![Last commit](https://img.shields.io/github/last-commit/EnrowAPI/catch-all-email-verifier-rust)](https://github.com/EnrowAPI/catch-all-email-verifier-rust/commits)

Verify emails on catch-all domains with deterministic verification. Most verifiers mark catch-all emails as "risky" or "unknown" -- this one tells you if the specific mailbox actually exists.

Powered by [Enrow](https://enrow.io) -- deterministic email verification, not probabilistic.

## The catch-all problem

A catch-all (or accept-all) domain is configured to accept mail sent to any address at that domain, whether or not the specific mailbox exists. This means `anything@company.com` will not bounce at the SMTP level, so traditional email verifiers cannot distinguish real inboxes from non-existent ones. They return "accept-all", "risky", or "unknown" and leave you guessing.

Enrow uses deterministic verification techniques that go beyond SMTP handshake checks, resolving the actual mailbox existence on catch-all domains. The result is a clear valid/invalid verdict instead of an inconclusive shrug.

## Installation

Add to your `Cargo.toml`:

```toml
[dependencies]
catch-all-email-verifier = "1.0"
tokio = { version = "1", features = ["full"] }
```

## Simple Usage

```rust
use catch_all_email_verifier::{verify_catch_all, get_verification_result, VerifyCatchAllParams};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let params = VerifyCatchAllParams {
        email: "tcook@apple.com".into(),
        webhook: None,
    };

    let verification = verify_catch_all("your_api_key", &params).await?;
    let result = get_verification_result("your_api_key", &verification.id).await?;

    println!("{}", result.email.unwrap_or_default());         // tcook@apple.com
    println!("{}", result.qualification.unwrap_or_default()); // valid

    Ok(())
}
```

`verify_catch_all` returns a verification ID. The verification runs asynchronously -- call `get_verification_result` to retrieve the result once it's ready. You can also pass a `webhook` URL to get notified automatically.

## Bulk verification

```rust
use catch_all_email_verifier::{verify_catch_all_bulk, get_verification_results, VerifyCatchAllBulkParams, BulkVerification};

let params = VerifyCatchAllBulkParams {
    verifications: vec![
        BulkVerification {
            email: "tcook@apple.com".into(),
            custom: None,
        },
        BulkVerification {
            email: "satya@microsoft.com".into(),
            custom: None,
        },
        BulkVerification {
            email: "jensen@nvidia.com".into(),
            custom: None,
        },
    ],
    webhook: None,
};

let batch = verify_catch_all_bulk("your_api_key", &params).await?;
// batch.batch_id, batch.total, batch.status

let results = get_verification_results("your_api_key", &batch.batch_id).await?;
// results.results -- Vec<VerificationResult>
```

Up to 5,000 verifications per batch. Pass a `webhook` URL to get notified when the batch completes.

## Error handling

```rust
match verify_catch_all("bad_key", &params).await {
    Ok(result) => println!("Verified: {:?}", result),
    Err(e) => {
        // e contains the API error description
        // Common errors:
        // - "Invalid or missing API key" (401)
        // - "Your credit balance is insufficient." (402)
        // - "Rate limit exceeded" (429)
        eprintln!("Error: {}", e);
    }
}
```

## Getting an API key

Register at [app.enrow.io](https://app.enrow.io) to get your API key. You get **50 free credits** (= 200 verifications) with no credit card required. Each verification costs **0.25 credits**.

Paid plans start at **$17/mo** for 1,000 credits up to **$497/mo** for 100,000 credits. See [pricing](https://enrow.io/pricing).

## Documentation

- [Enrow API documentation](https://docs.enrow.io)
- [Full Enrow SDK](https://github.com/EnrowAPI/enrow-rust) -- includes email finder, phone finder, reverse email lookup, and more

## License

MIT -- see [LICENSE](LICENSE) for details.
