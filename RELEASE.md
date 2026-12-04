# Building and signing a WatTunnel fork release

This fork pins its own RSA public key in both `install.sh` and `wattun-manager`.
The matching private key must remain offline and must never be committed to this repository.

## Build

The `Fork CI` workflow runs Go tests, checks shell syntax, builds the Linux amd64 engine, and uploads an unsigned artifact containing:

- Linux amd64 and arm64 engine binaries
- Windows amd64 engine binary
- Linux amd64 and arm64 wprobe binaries
- Windows amd64 wprobe binary
- `wattun-manager`
- `install.sh`
- per-binary `.sha256` sidecars
- `SHA256SUMS`

## Sign the release checksum manifest

After downloading and extracting the CI artifact, sign the exact `SHA256SUMS` file with the private key that matches the public key pinned in the two scripts:

```sh
openssl dgst -sha256 -sign release-private.pem -out SHA256SUMS.sig SHA256SUMS
openssl dgst -sha256 -verify release-public.pem -signature SHA256SUMS.sig SHA256SUMS
```

The verification command must print `Verified OK`. Upload every generated payload from `dist/`, plus `SHA256SUMS.sig`, together to a GitHub Release. Keep the filenames unchanged. Do not change any payload after signing.

## Important

- The private key is not stored in GitHub, Actions, or this repository.
- The current CI artifact is not yet a signed release and must not be used as an online release.
- The installer verifies the signed manifest and checks the engine and manager hashes before installing release assets.
- The CI package job builds Linux amd64, Linux arm64, and Windows amd64 engine payloads (plus matching wprobe payloads). No VPS has been modified by this workflow.

## Fork signing identity

This fork keeps its own RSA public key embedded in `install.sh` and `wattun-manager`.
The matching private signing key remains offline and must never be committed. Sign the fork's
generated `SHA256SUMS` with that key and upload the signature with the exact unchanged assets.
