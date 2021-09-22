# Entries

## Popularity

EvilFlowers provides the ability to sort entries according to their popularity. Popularity is the number of acquisition downloads. If you wish, you can manually increase popularity by triggering `PFADD popularity:<entry_uuid> <visitor_uuid>` Redis command. HyperLogLog values are downloaded to the PostgreSQL database using periodical Celery task `popularity` which executes `python manage.py popularity` management command. 

Redis instance is defined using these environment variables:

- `REDIS_HOST`
- `REDIS_PORT`
- `REDIS_DATABASE`
