The initial Cardshop used to upload images via FTP to Kiwix's main download server and retrieve those either via FTP (for the physical card writer) or via HTTP for user-downloadable images.

The Cardshop now stores images into an [S3-compatible Cloud Object Store](https://aws.amazon.com/s3/). We are using [Wasabi](http://wasabisys.com/) at the moment but we'd ideally want to stick to the [S3 API](https://docs.aws.amazon.com/AmazonS3/latest/API/Welcome.html) so we can change provider easily.

**Note**: At the moment, we use wasabi-only features because Wasabi [doesn't implement `ObjectRetention`](https://wasabi.com/wp-content/themes/wasabi/docs/API_Guide/index.html#t=topics%2FOperations_on_Objects_Not_Supported_in_Wasabi.htm) so we use [Wasabi's Compliance feature](https://wasabi.com/wp-content/themes/wasabi/docs/API_Guide/index.html#t=topics%2FCompliance1.htm) instead. This is abstracted by our [storagelib](https://github.com/kiwix/python_storagelib) and could implement both in the future.

---

# How we use S3

* One bucket for private images (written to physical card)
* One bucket for public images
* Only creator workers can write on buckets

Bucket compliance with `DeleteAfterRetention` enabled means that any file uploaded to the bucket cannot be deleted before the set number of days (we use 1d). It also means that it is automatically deleted after that period.
We then customize the `RetentionTime` on each object with appropriate expiration datetime (we use +7d).

## Creating buckets

* Buckets prefixed with `org-kiwix-hotspot-cardshop-`
* Public-warehouse buckets must allow public read access
  * setting a bucket policy (see bellow) via UI
  * using `kiwixstorage.allow_public_downloads_on()`
* Buckets must enable Compliance with `DeleteAfterRetention` enabled and `RetentionTime` set to `1day`.
  * using the Web UI
  * using `kiwixstorage.set_bucket_autodelete_after(nb_days=1)`

### Public Access Bucket Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPublicDownloads",
      "Effect": "Allow",
      "Principal": "*",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::{bucket_name}/*"
    }
  ]
}
```

## Configuring the Cardshop

Uploading to S3 simply requires using an S3-enabled warehouse. This can be added from the Cardshop UI (in `scheduler` page).
To upload to S3, the url must use the `s3` scheme (it is replaced to `https` at runtime).

We typically use:
* `kiwix`:
  * `s3://s3.us-west-1.wasabisys.com/?bucketName=org-kiwix-hotspot-cardshop-warehouse`
  * `http://org-kiwix-hotspot-cardshop-warehouse.s3.us-west-1.wasabisys.com`
* `download`:
  * `s3://s3.us-west-1.wasabisys.com/?bucketName=org-kiwix-hotspot-cardshop-download`
  * `http://org-kiwix-hotspot-cardshop-download.s3.us-west-1.wasabisys.com`

### S3 torrents

In order to secure that image files are downloaded successfully by users we now offer download links as torrent files.
Creators create a `.torrent` file after creating the `.img` one and upload it aside. We then send the torrent file link instead.
At the moment, torrents only contain a webseed.

In order to create torrent file and use them for download, one must configure the `download_uri` using the `http+torrent` or `https+torrent` scheme.

```
http+torrent://org-kiwix-hotspot-cardshop-download.s3.us-west-1.wasabisys.com
```

## Configuring workers

Creator worker store their S3 credentials in two environment variables: `S3_ACCESS_KEY` and `S3_SECRET_KEY`.
Those are appended to `s3://` warehouse URLs while uploading.

# S3 Access Policies

* `CardshopWorker` policy allowing listing (`WorkersListOwnBuckets`) and writing (`WorkersRWOnCardshopProdBuckets`) to `org-kiwix-hotspot-cardshop-*` buckets
* `CardshopWorkers` policy limiting access to whitelisted IPs (`CardshopWorkersIPsWhiteList`)
* `cardshop-workers` group using the `CardshopWorkers` policy
* one user per creator worker (`demo-cardshop-worker` for main one), each member of `cardshop-workers` group with additional `CardshopWorker` policy

## `CardshopWorker` Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CardshopWorkersListOwnBuckets",
      "Effect": "Allow",
      "Action": "s3:ListAllMyBuckets",
      "Resource": "arn:aws:s3:::"
    },
    {
      "Sid": "WorkersRWOnCardshopProdBuckets",
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": "arn:aws:s3:::org-kiwix-hotspot-cardshop-*"
    }
  ]
}
```

## `CardshopWorkers` Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CardshopWorkersIPsWhiteList",
      "Effect": "Deny",
      "Action": "s3:*",
      "Resource": "arn:aws:s3:::org-kiwix-hotspot-cardshop-*",
      "Condition": {
        "NotIpAddress": {
          "aws:SourceIp": [
            "197.155.137.102",
            "195.154.81.22",
            "62.220.153.85/24"
          ]
        }
      }
    }
  ]
}
```