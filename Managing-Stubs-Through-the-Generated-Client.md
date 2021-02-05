In v1.4.0 we added a client to allow the creation of stubs in a way very similar to how we would do in unit tests.

Please refer to the [Getting Started](https://github.com/carvalhorr/protoc-gen-mock/wiki/Getting-started) page for information on how to use the tool. In this wiki we will focus on how to use generated client instead of the REST API directly to manage the stubs.

We will start with the Protobuf definiton.


```protobuf
syntax = "proto3";

package carvalhorr.greeter;

option go_package = ".;greeter_service";

service Greeter {
	rpc Hello(HelloRequest) returns (HelloResponse) {}
}

message HelloRequest {
	string name = 1;
}

message HelloResponse {
	string greeting = 1;
}

```

After generating the mock you can use the generated client to create stubs like this:

```go
m := greetservice.NewGreeterRemoteMockClient("127.0.0.1", 1068)
	md := metadata.Pairs("key1", "value1", "key2", "value2")
	ctx := metadata.NewOutgoingContext(context.Background(), md)
	m.OnHello(ctx, &greetservice.HelloRequest{Name: "Rodrigo"}).
		Return(&greetservice.HelloResponse{Greeting: "Hello, Rodrigo."})

	m.OnHello(ctx, &greetservice.HelloRequest{Name: "Carvalho"}).
		Error(codes.NotFound, "Not found")
```
And finally, after the stubs are no longer needed, just delete them by calling:

```go
	m.Clear()
```

