# Generating Keys

in-toto metadata is signed with cryptographic keys. The command line tools
accept private key files in PKCS8/PEM format (via `--signing-key`) and public
key files in SubjectPublicKeyInfo/PEM format (e.g. via `--verification-keys`
of `in-toto-verify`). Supported key types are `rsa`, `ed25519` and `ecdsa`
(nistp256).

You can generate such key files with third-party tooling, for example
[OpenSSL](https://openssl.org). The commands below create a private key file
and the corresponding public key file for each supported key type.

## Ed25519

```sh
openssl genpkey -algorithm ed25519 -out ed25519_private.pem
openssl pkey -in ed25519_private.pem -pubout -out ed25519_public.pem
```

## ECDSA (nistp256)

```sh
openssl genpkey -algorithm ec -pkeyopt ec_paramgen_curve:P-256 -out ecdsa_private.pem
openssl pkey -in ecdsa_private.pem -pubout -out ecdsa_public.pem
```

## RSA

```sh
openssl genpkey -algorithm rsa -pkeyopt rsa_keygen_bits:3072 -out rsa_private.pem
openssl pkey -in rsa_private.pem -pubout -out rsa_public.pem
```

## Encrypted Private Keys

To protect a private key file with a password, convert it to an encrypted
PKCS8 file. OpenSSL prompts for the password:

```sh
openssl pkcs8 -topk8 -in ed25519_private.pem -out ed25519_private_encrypted.pem -v2 aes-256-cbc
```

Pass the password to the command line tools with `--password [<password>]`.
Passing `--password` without a value opens a prompt, so the password does not
have to appear on the command line:

```sh
in-toto-run --step-name build --signing-key ed25519_private_encrypted.pem --password -- echo "build"
```

Keep private key files secret and only share the public key files, which are
used to verify signatures, for example:

```sh
in-toto-verify --layout root.layout --verification-keys ed25519_public.pem
```
