---
"hsm-adapter": minor
---

Breaking: the issuer adapter's `GenerateRSAKeyPair` generates an RSA key pair for an `RSAKeyUsage` (the card's EMV ICC key, a TR-34 signing key or a TR-34 key transport key). The request takes `usage`, `modulus_bits` and `public_exponent`. The response returns `private_key_under_lmk`, the clear `clear_public_key`, and, where the HSM provides them, `public_key_under_lmk` and `check_digits`. The request fields `public_exponent_or_curve` and `size_modulus`, and the response fields `public_key`, `private_key` and `key_slot`, are removed and their numbers and names reserved.

New `ImportRSAPublicKey` RPC on the issuer adapter: imports another party's RSA public key, such as a TR-34 receiving device's. The request takes either a `public_key` the caller already trusts or an `x509_certificate`, which the HSM verifies against a trusted CA public key (`ca_public_key_under_lmk`) before importing the key. The response returns the key under the LMK/MFK and in clear.

The RSA messages document how each field maps to the Atalla AT1000 and the Thales payShield 10K.

The merchant adapter gets the same two RPCs, `GenerateRSAKeyPair` and `ImportRSAPublicKey`, with the same messages.
