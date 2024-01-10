# Create a .proto file, aka. protocol definition

`helloworld/helloworld/helloworld.proto`

```txt
option go_package = "google.golang.org/grpc/examples/helloworld/helloworld";
package helloworld;
```

- `go_package` option defines the import path of the package which will contain all the generated code for this file. The go package name will be the last path component of the import path. In this case, the go package name will be "helloworld"
- The `package` specifier is optional but is strongly recommended. The way a package specifier affects the generated code depends on language. In Go, the `package` directive(?) is ignored, and the `.pb.go` file is in the package named after the corresponding `go_proto_library` Bazel rule. For opensource projects, you MUST provide either a `go_package` option or set the Bazel `-M` flag. <https://protobuf.dev/programming-guides/proto3/#packages>

# Generate gRPC code

```bash
protoc \
  --go_out=. \
  --go_opt=paths=source_relative \
  --go-grpc_out=. \
  --go-grpc_opt=paths=source_relative \
  helloworld/helloworld.proto
```

- Flags specific to the `protoc-gen-go` plugin are provided by a `--go_opt` flag.
- Flags specific to the `protoc-gen-go-grpc` plugin are provided by a `--go-grpc_opt` flag.
- `paths=source_relative` the output files (`pb.go` and `pb.grpc.go`) are placed in the same directory as the input file (`.proto`)

Reference:

- <https://grpc.io/docs/languages/go/quickstart/>
- <https://protobuf.dev/reference/go/go-generated/>
