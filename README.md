# Distributed computing through a chat application

A user sends a two-word message. To make it arrive exactly as written, a client and server must agree where the recipient ends, how long the message is and what counts as an acknowledgment. Add a second machine and the same action raises questions about ordering and recovery.

These course projects approach distributed systems through the path of a chat message, from the first bytes written to a socket to the coordination required when replicas disagree.

These assignments were part of Harvard COMPSCI 2620. The client implementations share a familiar user action, making the protocol differences easier to isolate. When diagnosing a failure, it helps to ask which boundary was crossed successfully. A correctly constructed string can still be framed incorrectly on a stream, and a successful read from one server says little about what another replica knows.

## Compare one operation

Suppose the recipient is `sam` and the message is `hi there`. The [custom client](Client/protocol_custom.py) builds a request with a length field.

```text
SEND sam 8 hi there
```

The [JSON client](Client/protocol_JSON.py) expresses the same operation with named fields.

```json
{"action":"send","recipient":"sam","message":"hi there"}
```

The custom form relies on a shared parsing convention. JSON preserves field names and string boundaries at the cost of extra bytes. The examples show the logical requests. Measuring actual overhead would also require capturing framing and responses.

The custom sender uses the character count before encoding as UTF-8. For this ASCII example the character and byte counts agree. A useful compatibility test would send a multilingual greeting and verify what the receiver considers a unit of length.

## From one connection to several processes

- [Protocol notes](protocol_design.md) describe the request and response vocabulary. Start by tracing the success and failure paths for a single operation.
- [Logical clocks](ScaleModelsLogicalClocks/README.md) introduce ordering. Ask which events are linked by a message and which could have happened independently.
- [Replicated gRPC](replication_grpc/README.md) introduces another question. What happens if a client loses its connection after sending a message but before receiving acknowledgment?

## Run the isolated client tests

```sh
PYTHONPATH=Client python3 -m unittest discover -s Client/test
```

The clients create their sockets when connecting. The tests replace the socket dependency in the module that uses it, allowing requests to be examined without opening a network connection. All **20 client tests** passed locally across both protocol implementations.

A separate integration run is needed to establish persistence, leader election or throughput. A useful next test would interrupt a connection at the acknowledgment boundary and count delivered messages after a retry. A duplicate and a missing message should be recorded as separate outcomes.

[Course notebook and server setup (archive)](https://github.com/thechenyuzhang/COMPSCI-2620/blob/7ddde2493d0332d49ffac93823d2aab76b19394b/README.md)

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)
