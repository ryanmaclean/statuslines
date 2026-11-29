# Maintainers

This file is the authoritative list of public keys trusted to sign
`catalog/MANIFEST.json`. CI (`.github/workflows/catalog-manifest-verify.yml`)
and `node scripts/manifest.mjs verify` parse the table below to look up the
signer named in `catalog/MANIFEST.sig.json`.

## How signing works

We use a hybrid signature scheme: every manifest is signed by **both**
Ed25519 (RFC 8032, classical) and **ML-DSA-65** (FIPS 204, post-quantum
Dilithium-3). Verifiers require **both** signatures to pass — that way a
break in either scheme alone does not let a forgery through. Defense in
depth: classical *and* post-quantum.

Private keys never leave the maintainer's machine. The signing workflow
runs locally; CI only verifies.

## Becoming a maintainer (or rotating your key)

1. Run `node scripts/keygen.mjs --id <your-id>`.
2. The script writes the private key to
   `~/.config/statuslines/maintainer-<your-id>.json` (chmod 600) and
   prints a public-key row to stdout.
3. Paste that row into the table below (replacing the `TEMPLATE` row if
   you are bootstrapping the file).
4. Run `node scripts/manifest.mjs build` then
   `node scripts/manifest.mjs sign --key ~/.config/statuslines/maintainer-<your-id>.json`.
5. Commit `catalog/MANIFEST.json`, `catalog/MANIFEST.sig.json`, and this
   file. CI will refuse the push if any of those three are out of sync.

## Format

Strict markdown table. The verifier expects the header row exactly as
written below (`id | ed25519_pubkey | ml_dsa_65_pubkey`) followed by the
`---` separator and one row per maintainer. Public keys are base64.

`doctor` and `manifest verify` will fail if any value contains the
substrings `replace-me-ed25519`, `replace-me-ml-dsa-65`, or `TEMPLATE` —
this catches a forgotten replacement immediately.

## Maintainers

| id | ed25519_pubkey | ml_dsa_65_pubkey |
|---|---|---|
| ryanmaclean | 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 |
