Kopia can store backups in [Google Cloud Storage](http://cloud.google.com/storage) buckets - a highly available and low-cost storage solution that scales to virtually unlimited number of objects. You can choose between buckets of various durability and availability, located in any of Google Cloud regions around the world.

Kopia uses single bucket for all contents of [[Vault]] and [[Repository]].

Preparation
==

1. Go to <https://console.cloud.google.com/storage/browser> and create a new Cloud Storage bucket.
  - The bucket name must be globally unique. 
  - It's best to use unique, memorable name, e.g. `kopia-yournickname`. 
  - As part of setting up a bucket you may be asked to create cloud project and a billing account.
2. (Strongly recommended) Install [Google Cloud SDK](https://cloud.google.com/sdk/downloads)
 -  Once installed, make sure to login to your Google Cloud account by running: `gcloud auth login`

Creating vault in Google Cloud Storage
==

After you install Google Cloud SDK and create a bucket, creating Kopia [[Vault]] in a given storage bucket is as simple as running `kopia create`. You will be prompted to pick a strong password:

```shell
$ kopia create --vault gs://kopia-yournickname
Initializing repository in with format ENCRYPTED_HMAC_SHA256_AES256_SIV and maximum object size 20971520.
Enter password to create new vault: 
Re-enter password for verification: 
Initializing vault with encryption 'AES256_GCM'.
Saving vault configuration to '/Users/yournickname/.kopia/vault.config'.
Connected to vault: gs://kopia-yournickname

```

Once connected, you won't be prompted to enter the vault password again. The password is stored in `vault.config` file listed above. You may disconnect at any time and discard cached password by running:

```shell
$ kopia disconnect
```

Connecting to existing vault in Google Cloud Storage
==

To connect to existing [[Vault]] in Google Cloud Storage use `kopia connect`:

```shell
$ kopia connect --vault gs://kopia-yournickname
Enter password to open vault: 

Saving vault configuration to '/Users/yournickname/.kopia/vault.config'.
Connected to vault: gs://kopia-yournickname
```