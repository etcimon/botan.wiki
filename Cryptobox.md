Encryption using a passphrase
-----------------------------

This is a set of simple routines that encrypt some data using a
passphrase. They live in `botan.constructs.cryptobox` (`version(CryptoBox)`,
on `full` and `standard`). Use them for small secrets, not as a
general file-encryption API.

```D
string encrypt(in ubyte* input, size_t input_len,
               in string passphrase,
               RandomNumberGenerator rng);
```

Encrypt the contents using `passphrase`.

```D
string decrypt(in ubyte* input, size_t input_len, in string passphrase);

string decrypt(in string input, in string passphrase);
```

Decrypts something encrypted with encrypt.
