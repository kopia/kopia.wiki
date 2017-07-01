Vault is a storage area that keeps small pieces of data representing:

* [[Snapshot]] Manifests
* Snapshotting [[Policies|Snapshot Policy]]
* [[Repository Configuration]]

For ease of use, the Vault is typically colocated within the same [[BLOB Storage]] as [[Repository]].

Note that Vault is not content-addressable and vault items have assigned identifiers that help with common operations such as snapshotting or browsing old snapshots.