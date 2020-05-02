The gRPC mock server is capable of returning any success or error response. Ir order for it to know what response to send for a specific request it is necessary to create stubs and it is done through its REST API. When the gRPC server starts, by default it is listening on two different ports: 1068 and 10010. Port 1068 is the REST API endpoint that we will use to manage the stubs.

The API consists of two endpoints:

* [Stubs endpoint](#Stubs-endpoint)
* [Examples endoint](#Examples-endpoint)

The stubs stored in the server only live while the server is running. There is no provision to add support for persistent stubs storage. However, there is an open issue to add support to load stubs from the filesystem at start [Issue #1](https://github.com/carvalhorr/protoc-gen-mock/issues/1).

# Stubs endpoint

Endpoint: `/stubs`

Exposes a CRUD interface for stub management.

## Add Stub
Method: `POST`

Body: [Stub](#stub)

## Get Stubs

Method: `GET`

### Query Params
method `OPTIONAL`

If provided returns the only the stubs added for the gRPC method. Otherwise returns all stubs.

## Update Stub
Method: `PUT`

Body: [Stub](#stub)

## Delete Stub
Method: `DELETE`

Deletes all stubs. 

Optionally a method name can be provided as a query parameter, in that case all stubs stored for the provided method will be deleted.

Optionally a stub can be provided in the body, in that case only that stub will be deleted.

Body: [Stub](#stub) `OPTIONAL`

### Query params
method `OPTIONAL`

If provided all the existing stubs for the provided method will be deleted.

# Examples endpoint

Endpoint: `examples`

Returns auto-generated stub examples for all supported methods in the server.

## Get examples
Method: `GET`

# Stub
A stub has this basic structure:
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
            "details": {}
        }
    }
}
```
## stub.fullMethod
## stub.request
### stub.request.atch
### stub.request.content
### stub.request.metadata
## stub.response
### stub.response.type
### stub.response.content
## stub.response.error

The error to be returned in case the request matches the stub. Errors are described by [status.Status](https://pkg.go.dev/google.golang.org/grpc/status?tab=doc).

### stub.response.error.code

The error code. See [Code](https://pkg.go.dev/google.golang.org/grpc/codes?tab=doc#Code). In addition to the defined error codes, any unsigned int 32 can be used.

### stub.response.error.message

The error message.

### stub.response.error.details

See [Advanced error mocking](https://github.com/carvalhorr/protoc-gen-mock/wiki/Advanced-error-mocking) to learn how to add details to the error response.