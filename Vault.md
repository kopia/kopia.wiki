Vault is a storage area that keeps small pieces of data representing:

* Snapshot Manifests
* Snapshotting [[Policies|Snapshot Policy]]
* Repository Configuration

For ease of use, the Vault is typically colocated within the same [[BLOB Storage]] as [[Repository]].

Note that Vault is not content-addressable and vault items have assigned identifiers that help with common operations such as snapshotting or browsing old snapshots.

Vault Contents
===

Format Block
---

Each vault contains an unencrypted block named `format` describing the vault encryption format and key derivation algorithm:

```json
    {
      "version": "1",
      "uniqueID": "Rig5PvhA5HxHcfBV7MwY7US6XXwm40Sz5RzL1hEc4LM=",
      "keyAlgo": "scrypt-65536-8-1",
      "encryption": "AES256_GCM"
    }
```

All other vault blocks are encrypted using AES256 in [Galois/Counter Mode](https://en.wikipedia.org/wiki/Galois/Counter_Mode). The encryption key and authenticated data are derived from a master key. Master key is either provided in the form of a binary file or derived from a password using [Scrypt](https://en.wikipedia.org/wiki/Scrypt).

Repository Configuration Block
---

One encrypted block is of particular importance, the block named `repo`, which describes the location and format of the repository:

    ```json
        {
          "connection": {
            "type": "filesystem",
            "config": {
              "path": "/tmp/kopia-test-repo"
            },
          },
          "format": {
            "version": 1,
            "objectFormat": "ENCRYPTED_HMAC_SHA512_384_AES256",
            "secret": "TzQzQDQ7jfBf6/RGNJAIXYZMRbc4Ty8270wiLTfBUHU=",
            "maxInlineContentLength": 32768,
            "maxBlockSize": 20971520,
            "masterKey": "h1jU2A+tSnzRot2Me5ZQNdjjox6KUTqd8H9TqZvtypw="
          }
        }
    ```

Snapshot Blocks
---
