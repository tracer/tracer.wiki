Tracer supports various transports for sending spans from an application to the Tracer server.

# Transports

- [grpc](#grpc)

## grpc

The `grpc` backend uses gRPC for transmitting spans. It supports batching of spans to reduce network overhead. It uses a point to point connection between each application and the server. This means that the server needs to maintain one connection per application, and that third party analysis tools can't spy on the spans in real time, like it would be possible with a message queue such as Kafka.

### Server configuration

To configure the `grpc` transport on the server, add a `storage_transport.grpc` section like this to the configuration:

```
[storage_transport.grpc]
listen = ":9999"
```

### Application configuration
#### Go
To use the `grpc` transport with a tracer in Go, instantiate it like this:

```
storage, err := tracer.NewGRPC("localhost:9999", &tracer.GRPCOptions{
	QueueSize:     1024,
	FlushInterval: 1 * time.Second,
}, grpc.WithInsecure())
```

For a description of NewGRPC and its options, see the [API documentation](https://godoc.org/github.com/tracer/tracer#NewGRPC).