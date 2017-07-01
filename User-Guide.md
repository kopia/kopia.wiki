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

We will need to set up a [[Vault]] and [[Repository]] for storing all the data. Either cloud or local storage may be used. Click on one of the following links for information about provisioning storage using various providers.

* [[ Google Cloud Storage ]]
* [[ Local Filesystem ]]

Backing Up
===

Once a vault has been connected, backing up any directory is as simple as running `kopia backup` with a directory or file name:

```shell
$ kopia backup src/github.com/kopia/kopia
```

At the end of a backup, Kopia will print some statistics and [[Object ID]] and [[Backup Key]] that can be used to quickly access the backup data:

```
Root: D73db96a539ddc9054633fae40a972e42
Hash Cache: DH5c884b2ab772ddf0c00144d4d67cb21c
Key: v5955175662c099f4
{
  "source": {
    "host": "macbook-pro",
    "userName": "jarek",
    "path": "/Users/jarek/Projects/Kopia/src/github.com/kopia/kopia"
  },
  "description": "",
  "startTime": "2017-06-30T22:30:01.712090435-07:00",
  "endTime": "2017-06-30T22:30:04.637709885-07:00",
  "handle": "v5955175662c099f4",
  "root": "D73db96a539ddc9054633fae40a972e42",
  "hashCache": "DH5c884b2ab772ddf0c00144d4d67cb21c",
  "stats": {
    "repo": {
      "writtenBytes": 8484914,
      "encryptedBytes": 8484914,
      "hashedBytes": 8485154,
      "writtenBlocks": 298,
      "checkedBlocks": 299,
      "hashedBlocks": 299,
      "presentBlocks": 1
    },
    "dirCount": 302,
    "fileCount": 4,
    "totalSize": 7951056,
    "bundleCount": 292,
    "totalBundleSize": 2476285,
    "cachedDirectories": 0,
    "cachedFiles": 0,
    "nonCachedDirectories": 302,
    "nonCachedFiles": 296
  }
}
```

Kopia backups are incremental, so the next backup of the same directory will be very quick:

```shell
$ kopia backup src/github.com/kopia/kopia
```

Backup History
===

A history of any directory or file that has been backed up can be retrieved by `kopia backups <path>`:

```shell
$ kopia backups src/github.com/kopia/kopia

jarek@macbook-pro:/Users/jarek/Projects/Kopia/src/github.com/kopia/kopia
  v5955175662c099f4 2017-06-30 22:30:01 PDT       8 MB (+8.5 MB)
  v2d9ea902d83bb5dc 2017-06-30 22:36:16 PDT       8 MB (+74.8 KB)
  v2d9ea902d83bb5dc 2017-06-30 22:36:56 PDT       8 MB (no change)
```

For each backup, a backup key is displayed along with time, total and incremental backup size. Any two backups with the same key (`v2d9ea902d83bb5dc` in the above example) are exactly identical.

Accessing backups
===

Let's list contents of a backup @22:36:

```shell
$ kopia ls -l v2d9ea902d83bb5dc
drwxr-xr-x         0 30 Jun 17 22:34:26 .git                 <inline text content>
-rw-r--r--        96 17 Jun 17 15:59:04 .gitignore           S0,96,Dc548d4ebe247b5803495c4031aa3ee61
-rw-r--r--       930 20 Aug 16 17:24:16 .travis.yml          S96,930,Dc548d4ebe247b5803495c4031aa3ee61
drwxr-xr-x         0 17 Jun 17 15:09:24 .vscode              <inline text content>
-rw-r--r--     10763 12 Jun 16 17:15:11 LICENSE              S1026,10763,Dc548d4ebe247b5803495c4031aa3ee61
-rw-r--r--      2733 17 Jun 17 12:05:12 Makefile             S11789,2733,Dc548d4ebe247b5803495c4031aa3ee61
-rw-r--r--      4740 30 Nov 16 21:20:45 README.md            S14522,4740,Dc548d4ebe247b5803495c4031aa3ee61
drwxr-xr-x         0 29 Jan 17 07:39:19 blob                 <inline text content>
drwxr-xr-x         0 29 Jan 17 07:39:19 cmd                  <inline binary content>
-rw-r--r--      3839 04 Feb 17 21:48:22 connection.go        S19262,3839,Dc548d4ebe247b5803495c4031aa3ee61
-rwxr-xr-x       232 12 Jun 16 17:15:11 coverage.sh          S23101,232,Dc548d4ebe247b5803495c4031aa3ee61
drwxr-xr-x         0 21 Jun 17 06:46:59 doc                  <inline text content>
drwxr-xr-x         0 30 Jan 17 20:59:54 fs                   <inline text content>
drwxr-xr-x         0 25 Sep 16 16:27:28 fuse                 <inline text content>
drwxr-xr-x         0 30 Jan 17 19:37:15 internal             <inline text content>
drwxr-xr-x         0 20 Feb 17 18:10:04 repo                 <inline text content>
drwxr-xr-x         0 18 Jun 17 12:56:19 snapshot             <inline text content>
drwxr-xr-x         0 18 Jun 17 12:29:31 vault                <inline text content>
```

You can look at contents of files by using `kopia show` and pass the [[Object ID]]:

```shell
$ kopia show S96,930,Dc548d4ebe247b5803495c4031aa3ee61
<displays contents of .travis.yml>
```
You can descend into directories:

```shell
$ kopia ls -l v2d9ea902d83bb5dc/vault
-rw-r--r--      1860 28 Sep 16 16:50:58 creds.go             S0,1860,D45f709202f6f7bf9337ebf80c8bcfd4c
-rw-r--r--       141 13 Jun 16 20:35:06 doc.go               S1860,141,D45f709202f6f7bf9337ebf80c8bcfd4c
-rw-r--r--       346 28 Sep 16 16:50:48 format.go            S2001,346,D45f709202f6f7bf9337ebf80c8bcfd4c
-rw-r--r--      1535 28 Jan 17 21:24:01 objectid_storage.go  S2347,1535,D45f709202f6f7bf9337ebf80c8bcfd4c
-rw-r--r--       233 25 Aug 16 23:10:55 reader.go            S3882,233,D45f709202f6f7bf9337ebf80c8bcfd4c
-rw-r--r--      9782 18 Jun 17 12:29:31 vault.go             S4115,9782,D45f709202f6f7bf9337ebf80c8bcfd4c
-rw-r--r--      7046 28 Jan 17 21:24:01 vault_test.go        S13897,7046,D45f709202f6f7bf9337ebf80c8bcfd4c
-rw-r--r--       110 12 Jun 16 17:15:11 writer.go            S20943,110,D45f709202f6f7bf9337ebf80c8bcfd4c
````

And view contents of directory entries:

```shell
$ kopia ls -l v2d9ea902d83bb5dc/vault
-rw-r--r--      1860 28 Sep 16 16:50:58 creds.go             S0,1860,D45f709202f6f7bf9337ebf80c8bcfd4c
-rw-r--r--       141 13 Jun 16 20:35:06 doc.go               S1860,141,D45f709202f6f7bf9337ebf80c8bcfd4c
-rw-r--r--       346 28 Sep 16 16:50:48 format.go            S2001,346,D45f709202f6f7bf9337ebf80c8bcfd4c
-rw-r--r--      1535 28 Jan 17 21:24:01 objectid_storage.go  S2347,1535,D45f709202f6f7bf9337ebf80c8bcfd4c
-rw-r--r--       233 25 Aug 16 23:10:55 reader.go            S3882,233,D45f709202f6f7bf9337ebf80c8bcfd4c
-rw-r--r--      9782 18 Jun 17 12:29:31 vault.go             S4115,9782,D45f709202f6f7bf9337ebf80c8bcfd4c
-rw-r--r--      7046 28 Jan 17 21:24:01 vault_test.go        S13897,7046,D45f709202f6f7bf9337ebf80c8bcfd4c
-rw-r--r--       110 12 Jun 16 17:15:11 writer.go            S20943,110,D45f709202f6f7bf9337ebf80c8bcfd4c
````

```shell
$ kopia show S2001,346,D45f709202f6f7bf9337ebf80c8bcfd4c
<contents of format.go>
```