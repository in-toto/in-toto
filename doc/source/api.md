# API

The in-toto API provides various functions and {doc}`classes <model>` that you
can use to generate, consume, modify and verify in-toto metadata, as a more
feature-rich, programmable alternative to the {doc}`command line tools
<command-line-tools/index>`.

```{admonition} Cryptographic Signatures
:class: tip

in-toto metadata is signed with cryptographic keys via the *Signer API*
in [securesystemslib](https://github.com/secure-systems-lab/securesystemslib)
Please refer to its [documentation](https://python-securesystemslib.readthedocs.io/en/latest/signer.html)
for details about loading a `Signer` for "Evidence Generation".

For details about loading verification keys for "Supply Chain Verification",
see {ref}`loading-stand-alone-verification-keys`.
```

## Evidence Generation

```{eval-rst}
.. autofunction:: in_toto.runlib.in_toto_run
```

```{eval-rst}
.. autofunction:: in_toto.runlib.in_toto_record_start
```

```{eval-rst}
.. autofunction:: in_toto.runlib.in_toto_record_stop
```

```{eval-rst}
.. autofunction:: in_toto.runlib.in_toto_match_products

```

## Supply Chain Verification

```{eval-rst}
.. autofunction:: in_toto.verifylib.in_toto_verify
```

(loading-stand-alone-verification-keys)=
## Loading Stand-Alone Verification Keys

`in_toto.verifylib.in_toto_verify` expects a `layout_key_dict` mapping each
key identifier (`keyid`) to a public key dictionary. Likewise,
`Envelope.verify_signature` and `Metablock.verify_signature` expect that same
public key dictionary format, including the `"keyid"` field.

Since layout verification keys are not embedded in in-toto metadata, you must
load them from a separate source such as a PEM file. With legacy
`securesystemslib` key formats deprecated, load standard
SubjectPublicKeyInfo/PEM public keys (`rsa`, `ed25519`, or `ecdsa (nistp256)`)
using `pyca/cryptography` and convert them via `securesystemslib.signer.SSlibKey`:

```python
from typing import Any

from cryptography.hazmat.primitives.serialization import load_pem_public_key
from securesystemslib.signer import SSlibKey

from in_toto.models.metadata import Metadata
from in_toto.verifylib import in_toto_verify


def load_public_key_from_file(path: str) -> dict[str, Any]:
    """Load a public key from a SubjectPublicKeyInfo/PEM file."""
    with open(path, "rb") as f:
        data = f.read()

    crypto_public_key = load_pem_public_key(data)
    key = SSlibKey.from_crypto(crypto_public_key)

    # securesystemslib key dicts omit "keyid", which in-toto requires.
    key_dict = key.to_dict()
    key_dict["keyid"] = key.keyid
    return key_dict


layout = Metadata.load("root.layout")
key_dict = load_public_key_from_file("owner.pub")

# Pass as a {keyid: key_dict} mapping to in_toto_verify:
in_toto_verify(layout, {key_dict["keyid"]: key_dict})

# Or pass the key_dict directly to Metadata.verify_signature:
layout.verify_signature(key_dict)
```

This matches the pattern used internally by `in-toto-verify`
(`in_toto/models/_signer.py`). Other `securesystemslib.signer.Key` providers
can be used in the same way by calling `key.to_dict()` and adding
`key_dict["keyid"] = key.keyid`, provided `key.keyid` is a hex string (for
`layout_key_dict`) and the dictionary round-trips via `Key.from_dict`. See the
[securesystemslib Signer documentation](https://python-securesystemslib.readthedocs.io/en/latest/signer.html)
for available key providers.
