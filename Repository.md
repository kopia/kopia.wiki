Repository is a [content-addressable storage](https://en.wikipedia.org/wiki/Content-addressable_storage), which stores arbitrary **Objects** (files, directory listings, etc.) that can be referenced using [[Object Identifiers|Object ID]], which are human-readable strings.

Repository stores objects in a de-duplicated fashion - any piece of content is stored once and its identifier is derived from the content itself.

Repository objects are typically [[encrypted|Data Encryption]] with a an encryption key that's derived from the contents and a secret key stored in the [[Vault]].
