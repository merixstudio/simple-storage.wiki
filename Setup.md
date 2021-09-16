Install the `simple-storage` package:

```shell
pip install simple-storage
```

Select the storage type by setting the `STORAGES_BACKEND` environment variable to one of the following values:

- `storages.backends.file_system.FileSystemStorage` - for File System storage
- `storages.backends.amazon_s3.AmazonS3Storage` - for AWS S3 storage

Example:

```shell
export STORAGES_BACKEND=storages.backends.file_system.FileSystemStorage`
```

For further setup guide follow the page related to the specific storage. 