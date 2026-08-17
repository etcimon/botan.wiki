Key derivation functions are used to turn some amount of shared secret
material into uniform random keys suitable for use with symmetric
algorithms. An example of an input which is useful for a KDF is a
shared secret created using Diffie-Hellman key agreement.

The following methods are declared by the `KDF` interface and inherited by all `KDF` objects.

```D
SecureVector!ubyte deriveKey(size_t key_len, 
                               in Vector!ubyte secret, 
                               in string salt = "") const

SecureVector!ubyte deriveKey(size_t key_len, 
                               in Vector!ubyte secret,
                               in Vector!ubyte salt) const

SecureVector!ubyte deriveKey(size_t key_len, 
                               in Vector!ubyte secret, 
                               in ubyte* salt, size_t salt_len) const

SecureVector!ubyte deriveKey(size_t key_len, in byte* secret, 
                               size_t secret_len, in string salt) const
```

   All variations on the same theme. Deterministically creates a
   uniform random value from `secret` and `salt`. Typically `salt` is
   a label or identifier, such as a session id.

Create a `KDF` with `getKdf` from `botan.libstate.lookup` (not
`libstate` itself) and Unique-wrap it:

```d
Unique!KDF kdf = getKdf("HKDF(SHA-256)");
```

| SCAN name | Notes |
|---|---|
| `HKDF(SHA-256)` | Extract-then-expand. Also `HKDF-Extract` / `HKDF-Expand` |
| `HKDF-Expand-Label` | TLS 1.3 (`tls13 HkdfExpandLabel` in `botan.tls.tls13.cipher_state`) |
| `KDF2(SHA-256)` | IEEE 1363; still the usual choice for DH/ECDH |
| `SP800-108-*` / `SP800-56A` / `SP800-56C` | NIST KDFs (`full`) |
| `TLS-12-PRF` / `TLS-10-PRF` | Compiled for the TLS stack |

`version(HKDF)` is on both `full` and `standard`.
