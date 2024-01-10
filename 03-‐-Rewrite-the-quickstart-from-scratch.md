# Create a .proto file

`helloworld/helloworld/helloworld.proto`

```txt
syntax = "proto3";

option go_package = "google.golang.org/grpc/examples/helloworld/helloworld";

package helloworld;

service Greeter {
  rpc SayHello(HelloRequest) returns (HelloReply) {}
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```

- `go_package` option defines the import path of the package which will contain all the generated code for this file. The go package name will be the last path component of the import path. In this case, the go package name will be "helloworld"
- The `package` specifier is optional but is strongly recommended. The way a package specifier affects the generated code depends on language. In Go, the `package` directive(?) is ignored, and the `.pb.go` file is in the package named after the corresponding `go_proto_library` Bazel rule. For opensource projects, you MUST provide either a `go_package` option or set the Bazel `-M` flag. <https://protobuf.dev/programming-guides/proto3/#packages>
