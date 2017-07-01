Kopia is a personal cloud backup software optimized for single computers and home/office LANs. It supports secure backup and restore using consumer-owned storage. When using Kopia you're in complete control of storage - data can be backed up to a cloud storage provider or among computers under your control.

Features
====

* fast incremental backups
* decentralized content de-duplication (each piece of content is stored only once, saving space and upload bandwidth)
* strong content encryption
* ability to mount snapshots as local filesystems
* flexible expiration and cleanup policies

Operating system support includes Windows, macOS and Linux on x86, x64 and ARM. Kopia is distributed as single executable, so setup and and maintenance overhead is minimal.

Installation
====

Installation From Source
---

To build Kopia from the source code you need the latest version of [Go](https://golang.org/dl/) and run the following commands:

```
go get github.com/kopia/kopia/cmd/kopia
```

This will download and compile Kopia and place the binary in `$HOME/go/bin/kopia` (the path may be different if you have changed `GOPATH`). For convenience it's best to place `kopia` executable in a directory that's part of the system `PATH`.

Binary Releases
---

If you prefer, you can download a pre-built binary from the [Releases](https://github.com/kopia/kopia/releases). 

Setting Up
====

We will need to set up a [[Repository]] for storing all the data. Either cloud or local storage may be used. Click on one of the following links for information about provisioning storage using various providers.

* [[ Google Cloud Storage ]]
* [[ Local Filesystem ]]