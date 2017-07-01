Kopia supports three encryption modes:

* **Unencrypted** - object data in the [[Repository]] is stored unencrypted

    - This mode is recommended for repositories that are stored in trusted locations
    - Any user with access to of repository **can see the contents of all the files**, although they can't easily find names of files.
    - Single-user and shared repositories are supported.
    - This mode supports low-level recovery of data in events where the directory structures maintained by Kopia have been lost.

* **Single-key encryption** - object data is encrypted using shared key

    - Encryption key is shared among users and protected in each user's [[Vault]]
    - Any user with access to repository and the shared key **can decrypt all files**, although they can't easily find names of files.
    - Per-object initialization vector (synthetic IV, or SIV) is derived from the object contents and a secret that is also stored in the vault.
    - Object identifiers are typically short, for example: `Da76999788386641a3ec798554f1fe7e6`.
    - This mode is recommended for data owned by a single user or a set of trusted users trusting each other, where key sharing is feasible

* **Per-object encryption** - object data is encrypted using per-object key

    - Per-object encryption key is [derived from the object contents](https://en.wikipedia.org/wiki/Convergent_encryption) and a secret stored in users vaults.
    - Encryption key is stored as part of object identifier and is required to decrypt the object.
    - Object identifiers are relatively long, because they include 256-bit encryption keys for example: `Da76999788386641a3ec798554f1fe7e6.82f948a549f7b791a5b41915ee4d1ec3935357e4e2317250d0372afa2ebeeb3a`
    - Since the repository file names only include the first part of object identifier (`Da76999788386641a3ec798554f1fe7e6` in the example above), access to repository and knowledge of the shared secret is **not enough to decrypt files**, per-object encryption key is also required and that can be only obtained by having prior access to the directory storing the file, which in turn is only readable with access to its parent and so on, until the root directory, whose ID is stored encrypted in the Vault.
    - This mode is recommended for cases where more than one user is sharing a repository, when sharing encryption key is not feasible


Encryption Formats
===

The following formats can be selected when creating a repository.

| ID                                 |   Mode        | ObjectID Length |Encryption |
|------------------------------------|:-------------:|:---------------:|:---------:|
| `UNENCRYPTED_HMAC_SHA256`          |  Unencrypted  |      65         |           |
| `UNENCRYPTED_HMAC_SHA256_128`      |  Unencrypted  |      33         |           |
| `ENCRYPTED_HMAC_SHA256_AES256_SIV` |  Single-key   |      33         |  AES-256  |
| `ENCRYPTED_HMAC_SHA512_384_AES256` | Per-object-key|      98         |  AES-256  |
| `ENCRYPTED_HMAC_SHA512_AES256`     | Per-object-key|     130         |  AES-256  |

The default format is `ENCRYPTED_HMAC_SHA256_AES256_SIV` which is best-suited for single-user deployments.

This section describes the algorithm used for generating block ID and encryption key for each encryption mode based on `content` of the data and in some cases `secret` and `encryptionKey` secured in the [[Vault]]:

* **UNENCRYPTED_HMAC_SHA256**:
    * contents are not encrypted and stored in a block named:
    ```go
        blockID := BASE16(HMACSHA256(secret,content)
    ```
    * per-repository `secret` is stored in the [[Vault]]

* **UNENCRYPTED_HMAC_SHA256_128**:
    * contents are not encrypted and stored in a block named:
    ```go
        blockID := BASE16(TRUNCATE(HMACSHA256(secret,content),16)
    ```
    * per-repository `secret` is stored in the Vault
    * this mode produces shorter object identifiers (128-bit instead of 256-bit), which are somewhat easier to work with in interactive sessions

* **ENCRYPTED_HMAC_SHA256_AES256_SIV**:
    - block contents are encrypted with AES-256 in CTR mode with synthetic IV derived from the content:
    ```go
        iv := TRUNCATE(HMACSHA256(secret,content),16)
        cipherText := AES256CTR(encryptionKey,iv,content)
        blockID := BASE16(iv)
    ```
    - per-repository `encryptionKey` and `secret` are stored in the Vault

* **ENCRYPTED_HMAC_SHA512_384_AES256**:
    - block contents are encrypted with AES-256 in CTR mode with key derived from content and constant IV:
    ```go
        digest := HMACSHA512384(secret,content)
        blockID := BASE16(digest[0:16])
        encryptionKey := digest[16:48]
        iv := "kopiakopiakopiak"
        cipherText := AES256CTR(encryptionKey,iv,content)
    ```
    - per-repository `encryptionKey` and `secret` are stored in the Vault

* **ENCRYPTED_HMAC_SHA512_AES256**:
    - block contents are encrypted with AES-256 in CTR mode with key derived from content and constant IV:
    ```go
        digest := HMACSHA512(secret,content)
        blockID := BASE16(digest[0:32])
        encryptionKey := digest[32:64]
        iv := "kopiakopiakopiak"
        cipherText := AES256CTR(encryptionKey,iv,content)
    ```
    - per-repository `encryptionKey` and `secret` are stored in the Vault
