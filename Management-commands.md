This wiki page contains a list of management commands used in the digital academic library project. Management commands are used to perform various tasks such as exporting and importing catalogs, and setting up languages and currencies in the system.

Below is a table of the management commands available, followed by a detailed description of each command.

| Command                     | Description                           | Example Usage                 |
|------------------------------|---------------------------------------|-------------------------------|
| `dump_catalog`               | Exports a catalog and related data to a TAR archive | `python manage.py dump_catalog --id <UUID> --output <path>` |
| `load_catalog`               | Imports a catalog and related data from a TAR archive | `python manage.py load_catalog --input <path>` |
| `setup`                      | Sets up languages and currencies in the database | `python manage.py setup` |

# dump_catalog

This command exports a catalog along with its related metadata (entries, authors, categories, etc.) to a TAR archive. The archive contains both a JSON file with serialized data and related files stored on the system.

## Example Usage

```bash
python manage.py dump_catalog --id <UUID> --output /path/to/output.tar
```

## Arguments

| Argument  | Type   | Default   | Description                             |
|-----------|--------|-----------|-----------------------------------------|
| `--id`    | UUID   | None      | The UUID of the catalog to export       |
| `--name`  | string | None      | The unique `url_name` of the catalog    |
| `--output`| string | `<catalog_name>.tar` | The file path to save the TAR archive |

## Output

A TAR file containing a JSON file (entities.json) and any related files stored in the system.

## Use-cases

This command is useful when you need to back up or transfer a catalog, including all related data and files, between systems or environments.

# load_catalog

This command imports a catalog and its related data from a TAR archive, restoring both the catalog's metadata and associated files.


## Example Usage

```bash
python manage.py load_catalog --input /path/to/input.tar
```

## Arguments

| Argument    | Type   | Description                      |
|-------------|--------|----------------------------------|
| `--input`   | string | The path to the TAR archive      |


## Output

- Catalog and related data are restored into the database.
- Files stored in the system are moved to the appropriate locations.

## Use-case

This command is primarily used when restoring a catalog from a backup or when importing a catalog from a different environment.

# setup

This command initializes the database with supported languages and currencies based on the `pycountry` library.

## Example Usage

```shell
python manage.py setup
```

## Output

- Inserts or updates supported languages and currencies into the database.

## Use-case

The setup command is used during system initialization to ensure that all supported languages and currencies are available in the database, typically run during container startup.
