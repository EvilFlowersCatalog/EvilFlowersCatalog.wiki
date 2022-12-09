# Introduction

EvilFlowers currently supports two types of storage:

- `apps.files.storage.filesystem.FileSystemStorage`: Files are stored on local filesystem
- `apps.files.storage.s3_storage.S3Storage`: Files are stored on S3 compatible storage

Storage drivers are configured using `STORAGE_DRIVER` setting (configurable also as a environment variable) which contains a path to the driver class. Each storage driver require additional configuration defined in chapter bellow. Default driver is `apps.files.storage.filesystem.FileSystemStorage`.

# Storage drivers

## FileSystemStorage

## S3Storage