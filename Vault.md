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

Each snapshot is stored in the Vault in the form of a manifest that includes root [[Object ID]], identifier of a [[Hash Cache]] object and basic statistics and timing information about snapshotting operation.

Snapshots are stored in vault items named `S{sourceID}.{reverseTimestamp}.{random}` where:

* **sourceID** is a one-way hash of (username,hostname,path) in HMAC mode with a secret derived from the master key.
* **reverseTimestamp** is hexadecimal value N=2^63-1-(unix timestamp in nanoseconds) with the property that the latest snapshot comes back first in lexicographic sort order.
* **random** is random 64 bits

For example: `S174c79b68e2b9c3ce710fd0b30ba93da29a114e6.6b35a3bdcabe9c69.7c5e7951bb2d6c18`

This naming convention allows efficient lookup of snapshots for a known source path.
The contents of a snapshot manifest are encoded using JSON and have the following format:
```
{
  "source": {
    "host": "master",
    "userName": "root",
    "path": "/Volumes/Games"
  },
  "description": "",
  "startTime": "2017-06-21T23:01:05.485185942-07:00",
  "endTime": "2017-06-21T23:01:05.885283002-07:00",
  "handle": "v88acf432955f2d70",
  "root": "D5e5a5ec24e0f39befc30c7fbef51fd52",
  "hashCache": "DH0f702efcf8720bfb5fa23c23f04a748f",
  "stats": {
    "repo": {
      "readBytes": 1392,
      "decryptedBytes": 1392,
      "hashedBytes": 4080,
      "readBlocks": 1,
      "checkedBlocks": 2,
      "hashedBlocks": 2,
      "presentBlocks": 2,
      "validBlocks": 1
    },
    "dirCount": 3,
    "fileCount": 9,
    "totalSize": 23185622,
    "bundleCount": 1,
    "totalBundleSize": 10475,
    "cachedDirectories": 0,
    "cachedFiles": 10,
    "nonCachedDirectories": 3,
    "nonCachedFiles": 0
  }
}
```