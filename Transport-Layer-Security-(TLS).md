# Transport Layer Security (TLS)

Botan implements TLS **clients and servers** with no sockets of its own.
You feed ciphertext in with `receivedData` and write ciphertext out
through a `void delegate(in ubyte[])` callback. That is the entire
network contract. vibe.0’s `BotanTLSStream` is one such adapter.

## Versions

| Version | Status |
|---|---|
| TLS 1.0 / 1.1 / 1.2 | Implemented. Default offer is **1.2** |
| TLS 1.3 | Implemented behind `version(TLS_13)` (`full` config). Not implied by `version(TLS)` |
| DTLS 1.0 / 1.2 | Implemented. Consider it less exercised than TLS |
| SSL 3 | Not offered. `SSL_V3` is gone from `TLSProtocolVersion` |

```d
TLSProtocolVersion.latestTlsVersion();  // always TLS 1.2
TLSProtocolVersion.latestDtlsVersion(); // DTLS 1.2
```

`latestTlsVersion()` **stays 1.2** even when TLS 1.3 is compiled. To
negotiate 1.3 you must:

1. Compile with `version(TLS_13)` (the `full` configuration does).
2. Pass `TLSProtocolVersion(TLSProtocolVersion.TLS_V13)` as
   `offer_version` on the client.
3. Use a `TLSPolicy` whose `acceptableProtocolVersion` returns true
   for TLS 1.3. The **default policy rejects 1.3**.

vibe.0: `createTLSContext(..., TLSVersion.tls1_3)` offers 1.3;
`any` / `tls1_2` offer 1.2.

TLS 1.3 record protection, hello extensions, in-process handshake and
RFC 8448 vectors are in `botan.tls.tls13.*`. Default suite is
`TLS_AES_128_GCM_SHA256` (0x1301) with X25519. Optional
`version(TLS_13_PQC)` adds X25519MLKEM768 and other hybrids; default
policy does not advertise them (`offerTls13PqcHybrid()` is false).

## Delegates (frozen)

These signatures are the TLS API. They do not change for 1.3.

```d
alias DataWriter           = void delegate(in ubyte[]);
alias OnClearData          = void delegate(in ubyte[]);
alias OnAlert              = void delegate(in TLSAlert, in ubyte[]);
alias OnHandshakeComplete  = bool delegate(in TLSSession);
alias NextProtocolHandler  = string delegate(in Vector!string);
```

| Callback | When |
|---|---|
| `DataWriter` | Library has ciphertext to put on the wire. Copy if you cannot send immediately — the buffer is reused |
| `OnClearData` | Application plaintext arrived |
| `OnAlert` | A TLS alert (or, if heartbeats were negotiated, a heartbeat payload with a pseudo-alert) |
| `OnHandshakeComplete` | A handshake (initial or renegotiation) finished. Return `false` to skip session cache. Throw to abort |
| `NextProtocolHandler` | Server ALPN: pick one protocol or throw `NO_APPLICATION_PROTOCOL` |

OCSP/CRL HTTP is **not** a TLS constructor argument. Install it once:

```d
import botan.utils.http_util.http_util;
setHttpExchangeHandler((method, url, ct, body) {
    // one request, no redirect follow (SSRF)
    ...
});
```

vibe.0 wires `vibe.http.client.requestHTTP` with `maxRedirects = 0`
from `vibe.http.client`’s `shared static this`.

## TLSChannel

`TLSClient` and `TLSServer` share `TLSChannel`:

```d
size_t receivedData(in ubyte[] buf);          // ciphertext in
void send(in ubyte[] buf);                    // plaintext out (after handshake)
void close();
void sendAlert(in TLSAlert alert);
bool isActive();
bool isClosed();
bool timeoutCheck();                          // DTLS retransmit
void renegotiate(bool force_full = false);    // TLS 1.2; 1.3 uses KeyUpdate
Vector!X509Certificate peerCertChain();
SymmetricKey keyMaterialExport(in string label, in string context, size_t length);
```

`receivedData` returns how many more bytes are needed, or 0 on a
message boundary.

## TLSClient

```d
this(void delegate(in ubyte[]) socket_output_fn,
     void delegate(in ubyte[]) proc_cb,
     void delegate(in TLSAlert, in ubyte[]) alert_cb,
     bool delegate(in TLSSession) handshake_cb,
     TLSSessionManager session_manager,
     TLSCredentialsManager creds,
     in TLSPolicy policy,
     RandomNumberGenerator rng,
     in TLSServerInformation server_info = TLSServerInformation(),
     in TLSProtocolVersion offer_version = TLSProtocolVersion.latestTlsVersion(),
     Vector!string next_protocols = Vector!string(),
     size_t reserved_io_buffer_size = 16*1024);
```

The constructor immediately builds a ClientHello and calls
`socket_output_fn`. `server_info` is the SNI / hostname used for
certificate checks. `offer_version` is 1.2 by default; pass `TLS_V13`
to offer 1.3.

## TLSServer

```d
this(void delegate(in ubyte[]) output_fn,
     void delegate(in ubyte[]) data_cb,
     void delegate(in TLSAlert, in ubyte[]) alert_cb,
     bool delegate(in TLSSession) handshake_cb,
     TLSSessionManager session_manager,
     TLSCredentialsManager creds,
     TLSPolicy policy,
     RandomNumberGenerator rng,
     string delegate(in Vector!string) next_proto = null,
     SNIHandler sni_handler = null,
     bool is_datagram = false,
     size_t io_buf_sz = 16*1024);
```

`is_datagram` selects DTLS. `sni_handler` can swap session manager /
creds / policy per name. `nextProtocol()` returns the ALPN result
after the handshake.

## Sessions

`TLSSession` describes a completed handshake: `Version()`,
`ciphersuite()`, `serverInfo()`, `peerCerts()`, `srpIdentifier()`,
`secureRenegotiation()`.

Serialize with `encrypt(key, rng)` / `decrypt(...)` (AES-256-CBC +
HMAC-SHA-256 today) or `DER_encode()` (contains the master secret —
treat as secret).

### Session managers

* `TLSSessionManagerInMemory(rng, max_sessions = 1000, lifetime = 2.hours)`
* `TLSSessionManagerNoop` — never resumes
* `TLSSessionManagerSQLite` when compiled (`passphrase`, `rng`, `db_filename`). Hostnames are stored in plaintext.

Implement `TLSSessionManager` (`save`, `removeEntry`,
`loadFromSessionId`, `loadFromServerInfo`, `sessionLifetime`) for a
custom store.

## Policy

Override `TLSPolicy` methods. Defaults that matter:

| Hook | Default |
|---|---|
| `allowedCiphers` | AES-128/GCM, AES-256/GCM, ChaCha20Poly1305, then CCM / CBC. RC4, 3DES, SEED commented out |
| `allowedMacs` | AEAD, SHA-384, SHA-256 (SHA-1/MD5 off) |
| `allowedKeyExchangeMethods` | ECDH, ECDSA, ECDHE_RSA, ECDHE_ECDSA. Static RSA and FFDH off |
| `allowedSignatureMethods` | ECDSA then RSA |
| `allowedSignatureSchemes` | TLS 1.3 IANA names (`ecdsa_secp256r1_sha256`, `rsa_pss_rsae_sha256`, …, `ed25519` when compiled) |
| `allowedEccCurves` | x25519, brainpool 256/384/512, secp256/384/521r1, secp256k1 |
| `acceptableProtocolVersion` | TLS 1.0–1.2 and DTLS 1.2. **Rejects TLS 1.3** |
| `allowServerInitiatedRenegotiation` | true |
| `allowInsecureRenegotiation` | false |
| `minimumDhGroupSize` | 1024 (raise this in production) |
| `dhGroup` | `modp/ietf/2048` |
| `negotiateHeartbeatSupport` | false |
| `offerTls13PqcHybrid` | false |

A policy that accepts 1.3:

```d
class Offer13Policy : TLSPolicy
{
    override bool acceptableProtocolVersion(TLSProtocolVersion v) const
    {
        return !v.isDatagramProtocol() &&
            (v == TLSProtocolVersion(TLSProtocolVersion.TLS_V12) ||
             v == TLSProtocolVersion(TLSProtocolVersion.TLS_V13));
    }
}
```

## Credentials

See [[Credentials Manager]]. TLS 1.2 and 1.3 both call
`trustedCertificateAuthorities`, `verifyCertificateChain`,
`certChain`, `privateKeyFor`. 1.3 signature schemes are mapped to
existing `algoName` tokens (`"RSA"`, `"ECDSA"`, `"Ed25519"`) before
`certChain`.

Trust anchors: `CertificateStoreInMemory`,
`CertificateStoreFlatfile` (one PEM bundle),
`CertificateStoreSystem` (Windows `Root`+`CA`, POSIX well-known
bundle paths). See [[X.509 Certificates and CRLs]].

## Ciphersuites and alerts

`TLSCiphersuite`: `ciphersuiteCode()`, `toString()`, `kexAlgo()`,
`sigAlgo()`, `cipherAlgo()`, `macAlgo()`.

`TLSAlert`: `isValid()`, `isFatal()`, `type()`, `typeString()`.

`TLSProtocolVersion.VersionCode`: `TLS_V10`, `TLS_V11`, `TLS_V12`,
`TLS_V13`, `DTLS_V10`, `DTLS_V12`.

## Blocking helper

`TLSBlockingChannel` in `botan.tls.blocking` wraps the same four
delegates plus a `DataReader` (`ubyte[] delegate(ubyte[])`) for
apps that want a read/write loop. vibe.0’s `BotanTLSStream` uses this.

## Unique

```d
Unique!TLSSessionManagerInMemory sessions = new TLSSessionManagerInMemory(*rng);
Unique!TLSClient client = new TLSClient(write, onData, onAlert, onHs,
    *sessions, creds, policy, *rng);
```

Win32 DMD used to AV in TLS 1.3 record encrypt when `Unique!AEADMode`
was called through alias-this into the template `start()`. The library
now takes the class ref first; still Unique-wrap the channel itself.
