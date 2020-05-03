gRPC supports returning rich errors through the [status package](https://godoc.org/google.golang.org/grpc/internal/status). Letś start by examining the type `status.Status` starting with it's [proto definition](https://github.com/googleapis/googleapis/blob/master/google/rpc/status.proto):

```
message Status {
  int32 code = 1;
  string message = 2;
  repeated google.protobuf.Any details = 3;
}
```

The`code` and `message` fields are straightforward, however the `details` field adds a bit of complexity. The `repeated google.protobuf.Any details` translates into `func (s *Status) Details() []interface{}` in Go. It means that it can contain any `proto.Message`.

Now let's go back to the [stub definition](https://github.com/carvalhorr/protoc-gen-mock/wiki/Managing-stubs-using-the-REST-endpoint#stub) and examine the error details more carefully:

```
{
    "fullMethod": "/carvalhorr.greeter.Greeter/Hello",
    "request": {
        "match": "exact | partial",
        "content": {},
        "metadata": {}
    },
    "response": {
        "type": "success | error",
        "content": {},
        "error": {
            "code": 0,
            "message": "",
            "details": {
                "spec": {
                    "import": "github.com/carvalhorr/protoc-gen-mock/test-service",
                    "type": "Request"
                },
                "values": [
                    {
                       "specOverride": {},
                       "value": {}
                    },
                    {
                        "specOverride": {
                            "import": "github.com/carvalhorr/protoc-gen-mock/test-service",
                            "type": "Response"
                        },
                        "value": {}
                    }
                ]
            }
        }
    }
}
```