The gRPC mock server is capable of returning any success or error response. Ir order for it to know what response to send for a specific request it is necessary to create stubs and it is done through its REST API. When the gRPC server starts, by default it is listening on two different ports: 1068 and 10010. Port 1068 is the REST API endpoint that we will use to manage the stubs.

The API consists of two endpoints:

* [Stubs endpoint](#Stubs-endpoint)
* [Examples endoint](#Examples-endpoint)

# Stubs endpoint
Endpoint: `/stubs`

## Add Stub
Method: `POST`

Body: [Stub](#stub)

## Get Stubs

Method: `GET`

## Update Stub
Method: `PUT`

Body: [Stub](#stub)

## Delete Stub
Method: `DELETE`

Body: [Stub](#stub)

# Examples endpoint

