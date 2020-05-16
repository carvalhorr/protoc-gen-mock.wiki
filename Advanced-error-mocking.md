gRPC supports returning rich errors through the [status package](https://godoc.org/google.golang.org/grpc/internal/status). Let's start by examining the type `status.Status` starting with it's [proto definition](https://github.com/googleapis/googleapis/blob/master/google/rpc/status.proto):

```
message Status {
  int32 code = 1;
  string message = 2;
  repeated google.protobuf.Any details = 3;
}
```

The `code` and `message` fields are straightforward, however, the `details` field adds a bit of complexity. The `repeated google.protobuf.Any details` translates into `func (s *Status) Details() []interface{}` in Go. It means that it can contain any `proto.Message`.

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
                    "import": "",
                    "type": ""
                },
                "values": [
                    {
                       "specOverride": {
                            "import": "",
                            "type": ""
                       },
                       "value": {}
                    },
                    {
                        "specOverride": {
                            "import": "",
                            "type": ""
                        },
                        "value": {}
                    }
                ]
            }
        }
    }
}
```
The `response.error.details.spec` field is how we set the stub with any custom `proto.Message`. This type contains two fields: `import` and `type`. They correspond to the go import path and the type within that import respectively. Note that this is not the proto definition, but the generated go type instead. 

Let's illustrate how it should be used by giving an example with the [BadRequest](https://godoc.org/google.golang.org/genproto/googleapis/rpc/errdetails#BadRequest) error details. The stub for this would look like:

```
{
    "fullMethod": "/carvalhorr.greeter.Greeter/Hello",
    "request": {
        "match": "exact",
        "content": {
            "name": "John"
        },
        "metadata": {}
    },
    "response": {
        "type": "error",
        "content": {},
        "error": {
            "code": 1,
            "message": "",
            "details": {
                "spec": {
                    "import": "google.golang.org/genproto/googleapis/rpc/errdetails",
                    "type": "BadRequest"
                },
                "values": [
                    {
                        "value": {
                            "field_violations": [
                                {
                                    "field": "Name",
                                    "description": "Name is mandatory"
                                },
                                {
                                    "field": "Age",
                                    "description": "Age must be a positive number"
                                }
                            ]
                        }
                    }
                ]
            }
        }
    }
}

```

The stub above will make the gRPC mock server to return a BadRequest error details with the two field violations. In this example, the error response has only one instance of `BadRequest` in the `response.error.details`. The content of this instance is defined in it's `value` field. Note that the `value` field must adhere to the `response.error.details.spec`. 

Note that `response.error.code` must be greater than 0 (0 is response OK = Success). Click here to see full [list of error codes](https://github.com/grpc/grpc-go/blob/master/codes/codes.go).

It is possible to have different values in each entry of `response.error.details`. To do so it is necessary to use the value's `specOverride` field. But I will leave this topic for another [post](https://github.com/carvalhorr/protoc-gen-mock/wiki/Advanced-error-mocking---Returning-details-of-different-types).