# Welcome to the EvilFlowers OPDS Catalog Wiki

The EvilFlowers OPDS Catalog is a publication catalog server, developed using Python and compatible with the OPDS 1.2 specification. This project is built with Django, leveraging [django-api-forms](https://github.com/Sibyx/django_api_forms) and [pydantic](https://docs.pydantic.dev/latest/), and is crafted by students from [FIIT STU](https://www.fiit.stuba.sk/). 

## Features

- **OPDS 2.0**: Full [OPDS 2.0](https://drafts.opds.io/opds-2.0) JSON server with Readium LCP borrowing support - compatible with Thorium Reader and other modern reading apps.
- **OPDS 1.2**: Access your publications using [OPDS 1.2](https://specs.opds.io/opds-1.2) - suitable for e-book readers.
- **REST API**: Facilitates easy access and manipulation of catalog data for developers through CRUD operations.
- **Multiple storage options**: Store your documents on the filesystem path or S3 compatible storage.
- **Multi-tenant Catalog**: Supports multiple tenants, allowing separate catalogs for different user groups within the same server instance.
- **Authentication Support**: Offers both LDAP and local user authentication methods, ensuring secure access control.
- **Custom Feeds**: Users can organize publications into custom feeds, tailoring the catalog to specific needs or themes.
- **Publications Sharing**: Enables users to share publications with others, facilitating collaboration and distribution.
- **Annotation Storage**: Integrates with the EvilFlowersViewer project for storing annotations, enhancing the reading experience with personalized notes and highlights.
- **PDF Slicing & Editing**: Provides tools for slicing and editing PDF documents directly within the catalog, allowing for custom modifications and adjustments.
- **Asynchronous Task Processing with Celery**: EvilFlowers Catalog leverages a robust Celery-based distributed task system to efficiently handle resource-intensive and time-consuming jobs. This includes tasks like OCR processing, data extraction, and Readium package compression. By offloading these tasks to a scalable worker environment, the catalog ensures smooth and responsive user interactions while processing large datasets and files in the background.


## Getting Started

To get started with EvilFlowers OPDS, please follow the setup instructions available in the [README.md](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/master/README.md#installation).

## API Reference

- The OpenAPI specification is generated automatically from the source code using python `manage.py openapi command` (check the apps.openapi for more) and are published automatically for the `master` branch here: [https://elvira.digital/EvilFlowersCatalog/](https://elvira.digital/EvilFlowersCatalog/).
- Endpoint documentation is provided as an [Insomnia collection](https://insomnia.rest/run/?label=Evil%20Flowers%20Catalog%20API&uri=https%3A%2F%2Fgithub.com%2FSibyx%2FEvilFlowersCatalog%2Fblob%2Fmaster%2Fdocs%2FInsomnia_EvilFlowers.json).

## Collaboration Tools

- **GitHub Issues**: We use GitHub Issues to track bugs, enhancements, and other tasks. Feel free to submit issues for any problems you encounter or improvements you suggest.
- **GitHub Projects**: Our project management is done through GitHub Projects. This tool helps us organize and prioritize our work, providing transparency on the project's progress.

## Contributing

Contributions are welcome! Check out our [Contributing Guidelines](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/master/CONTRIBUTING.md) for more information on how to get involved.

## License

EvilFlowers OPDS is distributed under the [MIT License](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/master/LICENSE).

## Table of Contents

- [Home](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki)
- [Asynchronous Tasks](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Asynchronous-Tasks)
- [Entries](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Entries)
- [Security](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Security)
- [Settings & Enumerations](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Settings-&-Enumerations)
- [Storage](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Storage)
- **OPDS & Readium**
  - [OPDS 2.0 Server](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/OPDS-2)
  - [Readium LCP Integration](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Readium-LCP-Integration)
  - [Readium LCP Deployment](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Readium-LCP-Deployment)
  - [Readium LCP Client Integration](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Readium-LCP-Client-Integration)
  - [Thorium Reader Setup Guide](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/develop/docs/readium/thorium-setup-guide.md)
- [Contributing](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/master/CONTRIBUTING.md)
- [License](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/master/LICENSE)
