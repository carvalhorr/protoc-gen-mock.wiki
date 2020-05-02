The gRPC mock server is capable of returning any success or error response. Ir order for it to know what response to send for a specific request it is necessary to create stubs and it is done through its REST API. When the gRPC server starts, by default it is listening on two different ports: 1068 and 10010. Port 1068 is the REST API endpoint that we will use to manage the stubs.

The API consists of two endpoints:

* [Stubs endpoint](#Stubs-endpoint)
* [Examples endoint](#Examples-endpoint)

The stubs stored in the server only live while the server is running. There is no provision to add support for persistent stubs storage. However, there is an open issue to add support to load stubs from the filesystem at start [Issue #1](https://github.com/carvalhorr/protoc-gen-mock/issues/1).

# Stubs endpoint
Endpoint: `/stubs`

## Add Stub
Method: `POST`

Body: [Stub](#stub)

## Get Stubs

Method: `GET`

### Query Params
`method` OPTIONAL
If provided returns the only the stubs added for the gRPC method. Otherwise returns all stubs.

## Update Stub
Method: `PUT`

Body: [Stub](#stub)

## Delete Stub
Method: `DELETE`

Body: [Stub](#stub)

# Examples endpoint

