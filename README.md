# What does “message sent” mean?

**Harvard COMPSCI 2620 · Distributed Computing** · [Engineering notebook](https://docs.google.com/document/d/1pJsdxNyj0JfCWV2ZRaI3XJYShZaj2NPJFMj62kgvS14/edit?usp=sharing)

In these course assignments I followed one chat operation from a custom socket protocol to JSON, gRPC and replicated storage. The user action stayed simple. The meaning of a successful response changed with every layer.

## How many bytes does a greeting take?

For a recipient named `sam`, the [custom client](Client/protocol_custom.py) places the message length before the content. The [JSON client](Client/protocol_JSON.py) serializes a dictionary with Python's default `json.dumps` settings. The following counts cover the UTF-8 request payload passed to `sendall`, excluding transport overhead and responses.

| Message | Characters | UTF-8 message bytes | Custom request | JSON request |
|---|---:|---:|---:|---:|
| `hi there` | 8 | 8 | 19 bytes | 61 bytes |
| `你好` | 2 | 6 | 17 bytes | 65 bytes |

The shorter greeting makes the JSON request longer because default serialization escapes the two non-ASCII characters. The custom request declares a length of **2** while transmitting **6** message bytes. Both sides need to agree on the unit before using that number to read from a byte stream.

<details>
<summary>Reproduce the payload comparison with Python alone</summary>

The custom request for the first example is `SEND sam 8 hi there`. This snippet uses the same field order and encodings as the two clients.

```sh
python3 - <<'PY'
import json
for message in ("hi there", "你好"):
    custom = f"SEND sam {len(message)} {message}"
    structured = json.dumps({"action": "send", "recipient": "sam", "message": message})
    print(len(message), len(message.encode()), len(custom.encode()), len(structured.encode()))
PY
```

</details>

## What happens if the acknowledgment never arrives?

The [protocol notes](protocol_design.md) document the original operations. The [Protobuf definition](gRPC/proto/chat.proto) makes `SendMessage` a typed request and gives live notifications their own stream. The [logical clock exercise](ScaleModelsLogicalClocks/README.md) asks how different processes can order related events.

The [replicated server](replication_grpc/grpc_server.py) adds another decision. A client can lose the connection after the server records a message and before the client sees its ID. Retrying might duplicate the message. Treating the first attempt as successful might lose it.

For a recovery experiment, use the [three-server configuration](replication_grpc/README.md), interrupt the response after recording the write, and compare the recipient's history before and after a retry. Count missing and duplicated messages separately. This is a proposed failure test. The verified result here is **20 passing isolated client tests**.

<details>
<summary>Run the client tests without opening a connection</summary>

```sh
PYTHONPATH=Client python3 -m unittest discover -s Client/test
```

The clients create their sockets when connecting. The tests replace the socket dependency in the module that uses it, allowing requests to be examined without opening a network connection. All **20 client tests** passed locally across both protocol implementations.

[Course notebook and server setup (archive)](https://github.com/thechenyuzhang/COMPSCI-2620/blob/7ddde2493d0332d49ffac93823d2aab76b19394b/README.md)

</details>

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)
