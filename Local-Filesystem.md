Kopia can store backups in any local or locally-mounted filesystem.

The user needs to provision enough disk space to store contents of backups. To achieve high availability it's recommend to use [RAID](https://en.wikipedia.org/wiki/RAID) configuration and/or advanced filesystem/volume manager such as [btrfs](https://btrfs.wiki.kernel.org/index.php/Main_Page) or [zfs](https://en.wikipedia.org/wiki/ZFS). The details of such setup are beyond the scope of this article.

Creating vault in local directory
==

After you provision disk space for storing backups, you can create a [[Vault]] by running `kopia create`. You will be prompted to pick a strong password:

```shell
$ kopia create --vault /tmp/storage
Initializing repository in with format ENCRYPTED_HMAC_SHA256_AES256_SIV and maximum object size 20971520.
Enter password to create new vault: 
Re-enter password for verification: 
Initializing vault with encryption 'AES256_GCM'.
Saving vault configuration to '/Users/yournickname/.kopia/vault.config'.
Connected to vault: /tmp/storage
```

Once connected, you won't be prompted to enter the vault password again. The password is stored in `vault.config` file listed above. You may disconnect at any time and discard cached password by running:

```shell
$ kopia disconnect
```

Connecting to existing vault in local filesystem
==

To connect to existing [[Vault]] in Google Cloud Storage use `kopia connect`:

```shell
$ kopia connect --vault /tmp/storage
Enter password to open vault: 

Saving vault configuration to '/Users/yournickname/.kopia/vault.config'.
Connected to vault: /tmp/storage
```