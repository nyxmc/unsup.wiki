unsup has limited support for signed manifests. This can be used to verify the authenticity of a pack,
before it is downloaded and the code it contains executed.

Signing in unsup is enabled by setting the `public_key` setting in `unsup.ini`. The value can either be
`ed25519 KEY`, where KEY is the base64 of a bare Ed25519 EdDSA public key, or `signify KEY` where `KEY`
is the base64 component of an OpenBSD Signify public key file.

(`signify` support requires unsup v0.3.0 or later.)

When signing is enabled, all manifest files (manifest.json, version jsons, etc)
will additionally have a file named the same but with `.sig` appended downloaded. This will be interpreted
as a signature, and will be verified against the contents of the manifest file.

In Packwiz mode, only one signature is needed, as the entire format forms a chain of trust from the pack.toml.
The signature is named `unsup.sig` to avoid conflict with other potential consumers of Packwiz packs.

In `ed25519` signing mode, the `.sig` file is assumed to be a raw EdDSA binary signature. In `signify` mode, it
is assumed to be an OpenBSD Signify signature file.

Signed manifests are not useful if your pack uses insecure hash algorithms. It is strongly recommended to use
at least SHA-2. A warning will be printed if insecure algorithms are in use.

For example, this added to an unsup.ini:

```ini
public_key=signify RWTSwM40VCzVER3YWt55m4Fvsg0sjZLEICikuU3cD91gR/2lii/jk67B
```

Will result in a `manifest.json.sig` (native format) or `pack.toml.sig` (Packwiz format) file being downloaded, and
verified using the unsup release signing key, in Signify format.