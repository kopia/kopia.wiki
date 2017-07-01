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