# Overview

EvilFlowers Catalog utilizes a distributed task queue system based on Celery to manage and execute resource-intensive tasks asynchronously. This architecture allows the catalog to handle large datasets and files efficiently without blocking the main application, ensuring a smooth user experience.

## Architecture

The system is designed to offload heavy processing tasks to dedicated Celery workers, which can be deployed across multiple environments. These workers listen to a queue, execute tasks, and return the results asynchronously. This setup supports scalability, reliability, and separation of concerns, allowing different types of tasks to be managed independently.

- **Celery Workers**: Each worker is responsible for executing specific tasks. Some workers may be complex, requiring specialized dependencies like Go servers or Tesseract OCR, and are therefore separated into individual projects and Docker containers.
- **Task Queues**: Tasks are pushed to the queue by the main application and processed by the workers asynchronously.
- **Task Signatures**: Celery's signature feature allows tasks to be called with specific arguments and options, enabling flexible task execution.

# Available Workers and Tasks

Here is a list of currently available tasks and their respective workers:

| Task Name                             | Worker Project             | Description                                           |
|---------------------------------------|----------------------------|-------------------------------------------------------|
| `evilflowers_ocr_worker.ocr`          | `evilflowers-ocr-worker`    | Performs OCR on PDF files to make them searchable.    |
| `evilflowers_data_extractor.extract`  | `evilflowers-data-worker`   | Extracts metadata and content from various file types.|

# Usage and Task Signatures

To execute tasks in the EvilFlowers Catalog, you can use Celery's signature feature to create task signatures and apply them asynchronously. Each task is identified by its full module path and can be called with the necessary arguments.

```python
from celery import signature

# Define the task signature with the necessary arguments
ocr_task = signature("evilflowers_ocr_worker.ocr", args=["/path/to/source.pdf", "/path/to/destination.pdf", "eng"])

# Apply the task asynchronously
result = ocr_task.apply_async()

# Optionally, you can check the result or wait for completion
print(result.get())
```

## Worker Projects and Docker Containers

Some tasks require complex dependencies that are not feasible to bundle with the main EvilFlowers OPDS project. These tasks are implemented in separate projects and deployed in dedicated Docker containers. This separation ensures that each worker has the necessary environment and dependencies to perform its tasks without interfering with the main application or other workers.

## Implementing Tasks in the EvilFlowers OPDS Project

Not all tasks require a separate project. Simpler tasks, especially those that do not have heavy dependencies, can be implemented directly within the EvilFlowers OPDS project, typically inside the `apps.worker` app. These tasks can be managed alongside the main application and benefit from a shared environment.

# Conclusion

The Celery-based task queue system in EvilFlowers Catalog is designed to efficiently manage asynchronous jobs, ensuring the main application remains responsive while handling large files and datasets in the background. By distributing tasks across specialized workers, the system achieves scalability, flexibility, and maintainability, making it well-suited for processing-intensive operations.
