# OCSP

A client sends an OCSP request to a responder. The responder returns a
signed statement that a certificate is not revoked. HTTP is the usual
transport ([RFC 2560](https://www.ietf.org/rfc/rfc2560.txt) Appendix A).
Botan **never opens a socket**.

## HTTP attach

Install an app-owned handler once at process start:

```d
import botan.utils.http_util.http_util;

alias HttpExchangeHandler = HTTPResponse delegate(in string method,
                                                 in string url,
                                                 in string content_type,
                                                 const(ubyte)[] body);

setHttpExchangeHandler((method, url, ct, body) {
    // Issue exactly one request to `url`. Do not follow Location (SSRF).
    ...
});
```

vibe.0 registers `vibe.http.client.requestHTTP` with
`maxRedirects = 0` from `vibe.http.client`’s module constructor (not
from `vibe.stream.botan`, to avoid a module-ctor cycle).

The older `tcp_message_handler` (hostname + raw HTTP/1.0) remains a
fallback. Prefer `setHttpExchangeHandler`.

`ocspHttpPost(url, der)` POSTs `application/ocsp-request` and never
follows redirects.

## Request / response

`class OCSPRequest`:

```d
this(in X509Certificate issuer_cert, in X509Certificate subject_cert);
Vector!ubyte BER_encode() const;
string base64Encode() const;
```

`class OCSPResponse`:

```d
this(in CertificateStore trusted_roots, in Vector!ubyte response);
CertificateStatusCode statusFor(in X509Certificate ca, in X509Certificate subject) const;
```

Path validation can staple or fetch OCSP when
`PathValidationRestrictions` is constructed with
`ocsp_all_intermediates = true` (`PathValidationRestrictions.ocspAllIntermediates`).
TLS can send `status_request` when compiled with `OCSP_Staple`
(`full` config). Credentials may implement `ocspStaple(...)` to
supply a staple for the server certificate.

A failed HTTP fetch is not a hard path failure unless the restriction
requires revocation data (`require_rev = true`).
