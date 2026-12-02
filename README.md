# seine-patched — Seine miner v0.3.1 with dev fee disabled

Build of [zpalmtree/seine](https://github.com/zpalmtree/seine) v0.3.1 (BSD-3-Clause)
with `DEV_FEE_PERCENT` set to `0.0` instead of `2.0`.

## What changed

`src/dev_fee.rs`:

```diff
-pub const DEV_FEE_PERCENT: f64 = 2.0;
+pub const DEV_FEE_PERCENT: f64 = 0.0;
```

The existing guard in `DevFeeTracker::should_mine_dev()` short-circuits:

```rust
fn should_mine_dev(&self) -> bool {
    if self.fee_fraction <= 0.0 {
        return false;
    }
    ...
}
```

`fee_fraction = 0.0 / 100.0 = 0.0`, so no dev round ever starts. No division by zero,
no grace-period edge case. The `GRACE_PERIOD` (10 min) path is never reached.

## Build

```bash
git clone --depth 1 --branch v0.3.1 https://github.com/zpalmtree/seine.git
cd seine
sed -i 's/pub const DEV_FEE_PERCENT: f64 = 2.0;/pub const DEV_FEE_PERCENT: f64 = 0.0;/' src/dev_fee.rs
cargo build --release --locked
```

Toolchain: rustc 1.100.1, `--release` profile (`lto = "fat"`, `codegen-units = 1`).

## Artifact

| | |
|---|---|
| `bin/seine-linux-x86_64-devfee0.tar.gz` | x86_64 Linux binary |
| size (uncompressed) | 13,374,200 bytes |
| version | `seine v0.3.1` |
| md5 (binary) | `57ce0c8fcd95bac9ef1eb4054cb59221` |
| md5 (tar.gz) | `485e1bc5aeec59ff709b664e276d79f2` |

## Verify

After starting the miner with `--api-server`, read the control API:

```bash
TOK=$(cat <data-dir>/control-api.cookie)
curl -s -H "Authorization: Bearer $TOK" http://127.0.0.1:9977/v1/runtime/state \
  | grep -o '"dev_fee_percent":[^,}]*'
# → "dev_fee_percent":0.0
```

An unpatched build reports `2.0`.

## Notes

- `dev_fee_address` is still present in the binary and in the API response; it is simply
  never used because the fee fraction is zero.
- The binary is **not stripped** and **not** built by the upstream release workflow, so
  `--auto-update` declines to install over it (it only auto-updates release-workflow builds).
- No wallet addresses, no credentials, no infrastructure details are included in this repo.

## License

Upstream is BSD-3-Clause. This build keeps the same license; see `LICENSE`.
