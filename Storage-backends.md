Tracer has support for pluggable storage backends. Some backends work better at larger scale but may be harder to set up and maintain.

# Backends

- [postgres](#postgres)
- [null](#null)

## postgres

The `postgres` backend uses a PostgreSQL database to store spans. It should achieve good performance, but replicating PostgreSQL databases may be a bit cumbersome.

### Setup & Configuration

To set up the postgres backend, create a schema and import the `/storage/postgres/schema.sql` file. Create a user with access to the schema and the permissions necessary to select, insert and delete rows, as well as run `REFRESH MATERIALIZED VIEW`.

In your Tracer configuration, create a `storage.postgres` section such as this, substituting the correct values:

```
[storage.postgres]
url = "user=tracer dbname=postgres password=tracer sslmode=disable"
```

## null

The null backend is only useful for benchmarking transports, as it discards all data. Configuration wise, all it needs is an empty `storage.null` section.