# Popularity

EvilFlowers provides the ability to sort entries according to their popularity. Popularity is the number of acquisition downloads. If you wish, you can manually increase popularity by triggering `PFADD evilflowers:popularity:<entry_uuid> <visitor_uuid>` Redis command. HyperLogLog values are downloaded to the PostgreSQL database using CRON job which executes `python manage.py popularity` management command every 10min.

Redis instance is defined using these environment variables:

- `REDIS_HOST`
- `REDIS_PORT`
- `REDIS_DATABASE`