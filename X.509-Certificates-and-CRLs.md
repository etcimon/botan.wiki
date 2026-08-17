# X.509 certificates and CRLs

A certificate binds a *subject* to a public key, asserted by an
*issuer* signature. Botan’s type is `X509Certificate` in
`botan.cert.x509.x509cert`.

```d
PublicKey subjectPublicKey() const;   // take Unique!PublicKey ownership
X509DN subjectDn() const;
X509DN issuerDn() const;
string startTime() const;
string endTime() const;
Vector!string subjectInfo(in string what) const;
Vector!string issuerInfo(in string what) const;
bool matchesDnsName(in string name) const;
KeyConstraints constraints() const;
```

`subjectPublicKey()` returns a newly allocated key. Wrap it:

```d
Unique!PublicKey pk = cert.subjectPublicKey();
```

There is no `X509Store` type. Path building and revocation go through
`CertificateStore` + `x509PathValidate`.

## What’s in a certificate

`subjectInfo` / `issuerInfo` take a field name and return **all**
values (`Vector!string`), not a single `string`. Useful names:
`"Name"`, `"Country"`, `"Organization"`, `"Organizational Unit"`,
`"Locality"`, `"State"`, `"RFC822"`, `"URI"`, `"DNS"`, plus
extension keys such as `"X509v3.BasicConstraints.is_ca"`,
`"X509v3.ExtendedKeyUsage"`, `"X509v3.NameConstraints.permitted_dns"`.

Subject alternative names store rfc822, DNS, URI, and raw IPv4. Other
GeneralName forms are ignored. RFC 3779 AS/IP blocks decode into
`X509v3.ASIdentifiers.*` and `X509v3.IPAddrBlocks.*` when present.

Supported extensions: Key Usage, Extended Key Usage, Basic
Constraints, SAN/IAN (see above), Authority/Subject Key Identifier,
name constraints (DNS), RFC 3779.

## Reading certificates and CRLs

```d
auto cert1 = X509Certificate("cert1.pem");
auto input = DataSourceStream("certs2_and_3.pem");
auto cert2 = X509Certificate(input);
auto cert3 = X509Certificate(input);

auto crl = X509CRL("crl.pem");
```

PEM or DER is detected. Concatenated PEM files can be walked with a
`DataSource`. A PEM **bundle** of many CAs is
`CertificateStoreFlatfile` / `CertificateStoreInMemory.addFromFile`.

## Certificate stores

`CertificateStore` (`botan.cert.x509.certstor`) is the lookup
interface: `findCert(subject_dn, key_id)`, `findCrlFor`,
`allSubjects`, `certificateKnown`.

| Type | `version` | What it loads |
|---|---|---|
| `CertificateStoreInMemory` | `X509` | List of certs; ctor can walk a **directory**. `addFromFile` / `addCertificate` load a PEM bundle or a single cert |
| `CertificateStoreFlatfile` | `CertStore_Flatfile` | One PEM/DER **file** of self-signed CAs |
| `CertificateStoreSystem` | `CertStore_System` | OS trust: Windows `CertOpenSystemStore` (`Root` + `CA`); POSIX well-known bundle paths |

TLS asks `TLSCredentialsManager.trustedCertificateAuthorities` for
these stores. vibe.0 `useTrustedCertificateFile` loads a bundle via
`addFromFile` (not first-cert-only).

## Path validation

```d
PathValidationResult
    x509PathValidate(in X509Certificate end_cert,
                     in PathValidationRestrictions restrictions,
                     in CertificateStore store,
                     string hostname = "",
                     UsageType usage = UsageType.UNSPECIFIED);

PathValidationResult
    x509PathValidate(const ref Vector!X509Certificate end_certs,
                     in PathValidationRestrictions restrictions,
                     in CertificateStore store,
                     string hostname,
                     UsageType usage,
                     X509Time validation_time);
```

There are overloads that take `Vector!CertificateStore`.

`PathValidationResult`:

```d
bool successfulValidation() const;
string resultString() const;          // "Verified", "Cannot establish trust", …
X509Certificate trustRoot() const;
ref const(Vector!X509Certificate) certPath() const;
CertificateStatusCode result() const;
ref const(Vector!(RBTreeRef!CertificateStatusCode)) allStatuses() const;
```

`PathValidationRestrictions`:

```d
this(bool require_rev,
     size_t key_strength = 80,
     bool ocsp_all = false,
     int max_cert_chain_length = 9);
```

`require_rev` rejects a path with no CRL/OCSP
(`NO_REVOCATION_DATA`). `key_strength` 80 ≈ 1024-bit RSA; SHA-1 is
accepted only at that floor. `ocsp_all` fetches OCSP for
intermediates when an HTTP handler is installed
(see [[OCSP]]).

Hold any `subjectInfo(...)` `Vector` across a loop — a temporary
range into it is a use-after-free on some 32-bit / DMD combinations.

## Certificate authorities

`X509CA` in `botan.cert.x509.x509_ca`:

```d
this(in X509Certificate cert, in PrivateKey key, in string hash_fn = "SHA-256");
X509Certificate signRequest(in PKCS10Request req,
                            RandomNumberGenerator rng,
                            in X509Time start, in X509Time end);
X509CRL newCrl(RandomNumberGenerator rng, Duration to_expiration = Duration.zero);
X509CRL updateCrl(in X509CRL old_crl,
                  Vector!CRLEntry new_revoked,
                  RandomNumberGenerator rng,
                  Duration expires_in = Duration.zero);
```

Self-signed certs and PKCS #10 requests (`botan.cert.x509.x509self`):

```d
X509Certificate createSelfSignedCert(in X509CertOptions opts,
                                     in PrivateKey key,
                                     in string hash_fn,
                                     RandomNumberGenerator rng);
PKCS10Request createCertReq(in X509CertOptions opts,
                            in PrivateKey key,
                            in string hash_fn,
                            RandomNumberGenerator rng);
```

`X509CertOptions` fields: `common_name`, `country` (required),
`organization`, `org_unit`, `locality`, `state`, `email`,
`dns_name`, `uri`, `serial_number`, `challenge`, plus
`not_before` / `not_after` (`"2002/11/27 1:50:14"`), `CAKey()`,
`addConstraints`, `addExConstraints` (`"PKIX.ServerAuth"`,
`"PKIX.ClientAuth"`, …).

PKCS #12 import/export is compiled when `version(PKCS12)` is on
(`full`).
