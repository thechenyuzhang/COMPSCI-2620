# Distributed computing • Chat protocols, clocks and replication

The course projects move from defining a wire format to reasoning about ordering and failure. The same chat actions make it possible to compare a custom protocol with JSON and gRPC.

## How it works

Read [the protocol notes](protocol_design.md), then compare [the custom client](Client/protocol_custom.py) with [the JSON client](Client/protocol_JSON.py). Continue to [logical clocks](ScaleModelsLogicalClocks/README.md) and [replicated gRPC](replication_grpc/README.md) for the distributed experiments.

Run the client suite from the root on macOS or Linux. It substitutes sockets and tests request handling without starting a server. The clients now create sockets on connection, and the tests patch the modules they actually import.

## Offline check

```sh
PYTHONPATH=Client python3 -m unittest discover -s Client/test
```

## Results and limits

All 20 client tests passed locally. They cover both protocol clients. Server persistence, throughput, replication and leader election require independent integration runs.

[Course notebook and server setup at the original revision](https://github.com/thechenyuzhang/COMPSCI-2620/blob/7ddde2493d0332d49ffac93823d2aab76b19394b/README.md)
