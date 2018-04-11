

### `greeter_client.cc`

- a channel, created by `grpc::CreateChannel`, bound to an address and a credential.
- a stub, created by `helloworld::Greeter::NewStub`, given the channel.
- a context, that each RPC call could use a new instance.
- `stub->SayHello` returns a status.

### `greeter_server.cc`

- the service class, `helloworld::Greeter::Service`.
- the service implementation class, derived from the service class.
- a server builder, `grpc::ServerBuilder`.
  - `builder.AddListeningPort`
  - `builder.RegisterService`
- a server, built by `builder.BuildAndStart`.
- `server->Wait()` runs the server.

### `greeter_async_client.cc`

