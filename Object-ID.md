Object ID is used to address an object stored in a [[Repository]].

When objects get stored in a Repository, the user does not pick their identifiers, but instead the repository computes the identifier as a function of the contents of the object itself. Because of that property, the repository achieves data de-duplication: multiple identical objects will have the same object IDs, they can be stored only once, saving upload time and storage space.

* For very small binary objects (up to few kilobytes), the object identifier is `B` followed by base-64 encoded contents of the object.

    **EXAMPLE:** An object with 4 bytes `01 02 03 04` has identifier `BAQIDBA`.

* For very small text objects (ASCII files,  up to few kilobytes), the object identifier is `T` followed by the contents of the object.

    **EXAMPLE:** The text `quick brown fox` has identifier `Tquick brown fox`

* For medium-sized objects (less than about 20MB), Kopia applies [cryptographic hash function](https://en.wikipedia.org/wiki/Cryptographic_hash_function) to compute the message digest (typically 128-512 bits long), and stores the object contents in a **Block** whose name is the digest. Object for medium-sized objects is `D{digest}`.

    **EXAMPLE:** `Da76999788386641a3ec798554f1fe7e6` could be an identifier of an object whose cryptographic hash is a76999788386641a3ec798554f1fe7e6. In certain formats (see below) object identifier is followed by base-16 encoded per-object encryption key, such as `Da76999788386641a3ec798554f1fe7e6.82f948a549f7b791a5b41915ee4d1ec3935357e4e2317250d0372afa2ebeeb3a`

* Larger objects are split into chunks of 20MB which get stored as medium-sized objects. The list of object IDs representing chunks is then stored in JSON object known as Indirect Object, which is also stored in a repository. The resulting object ID is `I{digest of list object}`. Even assuming very long object IDs of 128 bytes, this scheme allows storing of upwards of 120000 object references in an Indirect object. This in turns allows representing objects of maximum size of over 2 terabytes or more.

* Sometimes smaller objects are combined into bundles. This allows all small files in a directory to be stored in a single medium-sized object. In order to refer to sections of the bundle objects `S{offset},{length},{bundle}` is used.

    **EXAMPLE:** `S2000,5000,Da76999788386641a3ec798554f1fe7e6` refers to a section of `Da76999788386641a3ec798554f1fe7e6` from byte 2000 till 6999