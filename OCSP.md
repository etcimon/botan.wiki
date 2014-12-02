A client makes an OCSP request to what is termed an 'OCSP responder'.
This responder returns a signed response attesting that the
certificate in question has not been revoked. One common way of making
OCSP requests is via HTTP, see [RFC 2560](https://www.ietf.org/rfc/rfc2560.txt) Appendix A for details.

`class OCSP_Request`:

```D
this(in X509_Certificate issuer_cert, in X509_Certificate subject_cert);
```

Create a new OCSP request

```D
Vector!ubyte BER_encode() const
```

Encode the current OCSP request as a binary string.

```D
string base64_encode() const;
```

Encode the current OCSP request as a base64 string.

`class OCSP_Response`:

```D
this(in Certificate_Store trusted_roots, in Vector!ubyte response);
```

Deserializes *response* sent by a responder, and checks that it
was signed by a certificate associated with one of the CAs
stored in *trusted_roots*.

```D
bool affirmative_response_for(in X509_Certificate issuer, 
                              in X509_Certificate subject) const

Returns true if and only if this OCSP response is not an error,
is signed correctly, and the response indicates that *subject*
is not currently revoked.

