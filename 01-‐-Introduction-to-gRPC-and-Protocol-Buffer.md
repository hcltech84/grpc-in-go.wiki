<https://grpc.io/docs/what-is-grpc/introduction/>

This page introduces you to gRPC and protocol buffers. gRPC can use protocol buffers as both its ...
- Interface Definition Language (IDL)
- Message interchange format.

# Overview

In gRPC, a client application can call methods on a server application on a different machine as if they were local objects, making it easier for you to create distributed application and service. As in many RPC systems, gRPC is based around the idea of defining a service, specifying methods that can be called directly with their parameters and return types. On the server side, the server implements this interface and runs a gRPC server to handle client calls. On the client side, the client has a stub (referred to as just a client in some languages) that provides the same method as the server.