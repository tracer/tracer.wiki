This page documents the formats of the built-in propagation formats. This information is primarily of use for people implementing Tracer libraries in other programming languages.

The propagation system injects a span's context into a carrier, such as a binary stream or HTTP headers. A span's context consists of the various IDs and flags describing a span, as well as the attached baggage items.

# Binary

A span context in the binary format consists of the following elements, in the order specified:

1. A uint64 trace ID
2. A uint64 span ID
3. A uint64 parent ID
4. A uint64 flags field
5. A uint64 specifying the number of baggage items
6. Zero or more baggage items

All uint64 are encoded in big endian byte order.

A baggage item is encoded as:

1. A uint64 specifying the length of the key, in bytes
2. A uint64 specifying the length of the value, in bytes
3. The key, as raw bytes
4. The value, as raw bytes

# Text map

The text map encodes a span context as a set of keys and values. These keys and values can be used as HTTP headers.

| Key                  | Value                                                  |
|----------------------|------------------------------------------------------- |
| Tracer-TraceId       | The trace ID, as a 64-bit zero-padded hex string       |
| Tracer-SpanId        | The span ID, as a 64-bit zero-padded hex string        |
| Tracer-ParentSpanId  | The parent span ID, as a 64-bit zero-padded hex string |
| Tracer-Flags         | The flags field, as a 64-bit base 10 integer           |
| Tracer-Baggage-&lt;key&gt; | A baggage item                                         |

All hex-encoded integers are 64 bit wide, encoded in big endian byte order and zero-padded. Example: 000000000001e240 denotes the value 123456.