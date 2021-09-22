# Popularity

EvilFlowers provides the ability to sort entries according to their popularity. Popularity is the number of acquisition downloads. If you wish, you can manually increase popularity by triggering `PFADD popularity:<entry_uuid> <visitor_uuid>` Redis command. HyperLogLog values are downloaded to the PostgreSQL database using periodical Celery task `popularity` which executes `python manage.py popularity` management command. This command is executed automatically using celery beats every 10min.

Redis instance is defined using these environment variables:

- `REDIS_HOST`
- `REDIS_PORT`
- `REDIS_DATABASE`

Celery instance is defined using these environment variables:

- `CELERY_BROKER_URL`

Celery broker is suppose to use different celery database as rest of the application.