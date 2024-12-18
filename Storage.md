# Introduction

EvilFlowers currently supports two types of storage:

- `apps.files.storage.filesystem.FileSystemStorage`: Files are stored on local filesystem
- `apps.files.storage.s3_storage.S3Storage`: Files are stored on S3 compatible storage

Storage drivers are configured using `EVILFLOWERS_STORAGE_DRIVER` setting (configurable also as a environment variable) which contains a path to the driver class. Each storage driver require additional configuration defined in chapter bellow. Default driver is `apps.files.storage.filesystem.FileSystemStorage`.

# Storage drivers

## FileSystemStorage

Stores data to your local filesystem. You have to provide `EVILFLOWERS_STORAGE_FILESYSTEM_DATADIR` environment variable with path to the existing data directory.

```ini
EVILFLOWERS_STORAGE_FILESYSTEM_DATADIR=/mnt/data
```

## S3Storage (Experimental ⚠️)

Stores data into compatible S3 storage (for example [AWS S3](https://aws.amazon.com/s3/) or [Minio](https://min.io/)). Example of the environment variables bellow:

```ini
EVILFLOWERS_STORAGE_S3_HOST=127.0.0.1
EVILFLOWERS_STORAGE_S3_ACCESS_KEY=
EVILFLOWERS_STORAGE_S3_SECRET_KEY=
EVILFLOWERS_STORAGE_S3_SECURE=False
EVILFLOWERS_STORAGE_S3_BUCKET=evilflowers
```