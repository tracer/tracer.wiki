Tracer supports various transports for querying spans and traces. Multiple query transports can be active at the same time.

# Transports

- [http](#http)
- [zipkinhttp](#zipkinhttp)

## http

The `http` query transport provides a JSON over HTTP API. 

### Configuration

An example configuration looks like this:

```
[query_transport.http]
listen = ":9998"
```

## zipkinhttp

The `zipkinhttp` query transport emulates the Zipkin v1 API, which provides JSON over HTTP. This transport is useful for use with existing tools written for Zipkin, such as the zipkin-ui web frontend that Tracer currently uses.

### Configuration

An example configuration looks like this:

```
[query_transport.zipkinhttp]
listen = ":9411"
```