---
type: docs
category: Gitsign
title: Inspecting Gitsign Signatures
weight: 20
---

## Inspecting the Certificate

Git commit signatures use [CMS/PKCS7 signatures](https://datatracker.ietf.org/doc/html/rfc5652), which include the short-lived signing certificate. You can print the certificate from a project's HEAD commit by running:

```shell
git cat-file commit HEAD | sed -n '/-BEGIN/, /-END/p' | sed 's/^ //g' | sed 's/gpgsig //g' | sed 's/SIGNED MESSAGE/PKCS7/g' | openssl pkcs7 -print_certs -text -noout
```

To see the full signature structure instead, replace `-print_certs -text -noout` with `-print -print_certs -text`.

You should receive output similar to this (long key, signature, and encoded values are shortened to `...`):

```console
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            01:23:45:67:89:ab:cd:ef:01:23:45:67:89:ab:cd:ef:01:23:45:67
        Signature Algorithm: ecdsa-with-SHA384
        Issuer: O=sigstore.dev, CN=sigstore-intermediate
        Validity
            Not Before: Jan  1 12:00:00 2026 GMT
            Not After : Jan  1 12:10:00 2026 GMT
        Subject:
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (256 bit field, 128 bit security level)
                pub:
                    04:...
                ASN1 OID: prime256v1
                NIST CURVE: P-256
        X509v3 extensions:
            X509v3 Key Usage: critical
                Digital Signature
            X509v3 Extended Key Usage:
                Code Signing
            X509v3 Authority Key Identifier:
                DF:D3:E9:CF:56:24:11:96:F9:A8:D8:E9:28:55:A2:C6:2E:18:64:3F
            X509v3 Subject Alternative Name: critical
                email:12345678+your-username@users.noreply.github.com
            1.3.6.1.4.1.57264.1.1:
                https://github.com/login/oauth
            1.3.6.1.4.1.57264.1.8:
                ..https://github.com/login/oauth
            1.3.6.1.4.1.57264.1.24:
                ...
            CT Precertificate SCTs:
                Signed Certificate Timestamp:
                    Version   : v1 (0x0)
                    Log ID    : DD:3D:30:6A:C6:C7:11:32:63:19:1E:1C:99:67:37:02:
                                A2:4A:5E:B8:DE:3C:AD:FF:87:8A:72:80:2F:29:EE:8E
                    Timestamp : Jan  1 12:00:00.161 2026 GMT
                    Extensions: none
                    Signature : ecdsa-with-SHA256
                                ...
    Signature Algorithm: ecdsa-with-SHA384
    Signature Value:
        ...
```

The fields to look at:

- **Issuer:** `sigstore-intermediate`, the Fulcio certificate authority for the public Sigstore instance.
- **Validity:** the certificate is valid for only 10 minutes. Verification relies on the Rekor entry (or a trusted timestamp) to show the commit was signed while the certificate was valid.
- **Subject Alternative Name:** the signer's identity, as reported by the OIDC provider. This is the value to pass to `gitsign verify --certificate-identity`. It may differ from the email in your Git config.
- **`1.3.6.1.4.1.57264.1.8` (Issuer V2) and `1.3.6.1.4.1.57264.1.1` (Issuer, deprecated):** Fulcio extensions holding the OIDC issuer, the value to pass to `--certificate-oidc-issuer`.
- **`1.3.6.1.4.1.57264.1.24` (Token Subject):** the subject from the OIDC token, which identifies the account that signed.
- **CT Precertificate SCTs:** proof that Fulcio recorded the certificate in its certificate transparency log.

Fulcio's [OID reference](https://github.com/sigstore/fulcio/blob/main/docs/oid-info.md) describes every extension.

## Verifying the Transparency Log

As part of signature verification, Gitsign not only checks that the given signature matches the commit, but also that the commit exists within the [Rekor]({{< relref "logging/overview">}}) transparency log.

The steps in this section apply to Gitsign's default `online` Rekor mode, where Gitsign stores the commit SHA in Rekor. In `offline` mode (`GITSIGN_REKOR_MODE=offline`), the Rekor details needed for verification are stored in the commit signature itself instead, so there is no entry to search for by commit SHA. `rekor-cli` also only works with Rekor v1, so these steps don't apply if you've set `gitsign.rekorVersion` to `2`. See [Verification](https://github.com/sigstore/gitsign/blob/main/docs/verification.md) in the Gitsign repository for how each mode works.

To manually validate that the commit exists in the transparency log, first you should obtain the relevant UUID from your Git history and then use `rekor-cli` to query for this entry. You can do this with the following commands:

```shell
uuid=$(rekor-cli search --artifact <(git rev-parse HEAD | tr -d '\n') | tail -n 1)
rekor-cli get --uuid=$uuid --format=json | jq .
```

If the commit was properly signed and stored in Rekor, you should obtain output similar to this (long encoded values are shortened to `...`):

```console
{
  "Attestation": "",
  "AttestationType": "",
  "Body": {
    "HashedRekordObj": {
      "data": {
        "hash": {
          "algorithm": "sha256",
          "value": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
        }
      },
      "signature": {
        "content": "MEQCIG...",
        "publicKey": {
          "content": "LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0t..."
        }
      }
    }
  },
  "LogIndex": 1234567890,
  "IntegratedTime": 1767268800,
  "UUID": "108e9186e8c5677a0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "LogID": "c0d23d6ad406973f9559f3ba2d1ca01f84147d8ffc5b8445c224f98b9591801d"
}
```

The `hash` value is the SHA-256 hash of the commit SHA, and `publicKey.content` is the base64-encoded signing certificate.

Notice that this will only check that Rekor has an entry with the provided UUID.

## Verifying the Commit Signature

To verify the commit signature and cross-validate it with Rekor, use `gitsign verify`. It checks the signature against the commit, checks that the certificate matches the identity and OIDC issuer you expect, and confirms the matching entry exists in Rekor:

```shell
gitsign verify --certificate-identity=<signer identity> --certificate-oidc-issuer=<OIDC issuer> HEAD
```

See [Verifying a Commit]({{< relref "tools/gitsign/overview#verifying-a-commit" >}}) for example output.

To inspect the certificate stored in the Rekor entry, first save it to a variable:

```shell
cert=$(rekor-cli get --uuid=$uuid --format=json | jq -r .Body.HashedRekordObj.signature.publicKey.content)
```

Then decode it and print it with `openssl`:

```shell
echo $cert | base64 --decode | openssl x509 -text -noout
```

The output has the same fields as the certificate shown at the top of this page.

Notice that **the Rekor entry uses the same certificate that was used to generate the Git commit signature**. This can be used to correlate the two messages, even though they signed different content!
